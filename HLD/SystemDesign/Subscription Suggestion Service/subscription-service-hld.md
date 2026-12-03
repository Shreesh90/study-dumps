# Subscription Suggestion & Management Service: HLD

> **Asked in:** 6029482 (3.3 YOE, selected, detailed prompt); 5294651 / 5223574 (2024, positive, "Subscription Management System").
> **Topics the interviewer probed:** **API design**, **database schema**, **system orchestration**, **splitting into microservices**.

### The problem (for an existing e-commerce app)
1. On the **order summary / cart page**, suggest a **subscription tier** (**Silver / Gold / Platinum**) based on the **cart amount**. If the cart changes, **re-suggest**.
2. Add the subscription as a **cart item**, **unselected by default**.
3. When the user **selects or deselects** it, the **cart total changes**.
4. **Orchestrate and manage the subscription** after purchase: activation, renewal, cancellation, expiry.

---

## ✅ Final Design at a Glance (TL;DR)

| Area | **Final choice** |
|---|---|
| Suggestion | **Stateless Suggestion Service** that keeps an **in-memory, versioned snapshot of rules + plans**. Lookup is O(log n) and makes **no DB call per request** |
| Rule propagation | **Version polling every ~30s**, then **load the full snapshot and swap it atomically** (`AtomicReference`). Optional lightweight **version-notification event**. **No CDC** |
| Rule conflicts | **Validated on publish** (half-open ranges `[min, max)`, no overlaps at the same segment + priority). Runtime **filter, then rank (specificity, then priority, then tie-break), then pick exactly one** |
| Cart | **One server-side cart per user** in **DynamoDB/Cassandra** (Redis only as an optional cache). **`version` on the cart** gives **optimistic concurrency** |
| Checkout | **Orchestrated saga** (Temporal or a saga table) across Order, Inventory, Subscription and Payment. **Forward recovery after payment succeeds** |
| Subscription store | **SQL (MySQL/Postgres) sharded by `user_id`**. **Guarded state machine** using **conditional updates**. **Transactional outbox** to publish events to Kafka |
| Renewal | **Two index-driven batch pollers** using `FOR UPDATE SKIP LOCKED`. A **`renewal_attempts` table** with **`UNIQUE(sub_id, cycle_no)`**. **Idempotent payments**. **Rate limiter** in front of the gateway. A **reconciliation job** |
| Entitlements | **Redis read model** built from subscription events. Readers check `expires_at` themselves |
| Safety | **Idempotency keys at every layer**, **outbox + consumers that dedupe**, **conditional state transitions** |

---

## 1. Functional Requirements

**In scope**
1. **Suggest a tier** from the cart amount, with **configurable thresholds** (changing them needs no deploy).
2. **Re-suggest** whenever the cart changes: item added or removed, quantity changed, coupon applied or removed.
3. Show the subscription as a **cart line item**, **unselected by default**.
4. **Select / deselect** updates the total, including a **benefit preview** such as free delivery.
5. **Checkout** buys the products **and** the subscription in **one payment**.
6. **Lifecycle:** activate, **auto-renew**, upgrade or downgrade, **cancel**, **expire**, and view the current plan.
7. **Entitlements:** other services can ask "**is this user Gold right now?**"
8. **Admin:** manage **plans** and **suggestion rules**.

**Out of scope:** payment gateway internals, how each benefit is computed, and ML personalisation (section 6.1 shows where it would plug in).

---

## 2. Non-Functional Requirements

| Concern | Target |
|---|---|
| **Suggestion latency** | **p99 < 50 ms**, because it sits on the cart's critical path |
| **Availability** | The cart must work even if suggestion is down (**fail open**) |
| **Consistency** | **Strong** for subscription state and payments. **Eventual** is fine for suggestions and the entitlement cache |
| **Correctness** | **No double charge**, **no double activation**, **at most one live subscription per user** |
| **Auditability** | Every state change and every payment attempt can be traced |

### Back-of-the-envelope estimate
- 100M users, **10M DAU**, about **100M cart mutations a day**, which averages ~1.2k/s and **peaks around 50k/s** in a sale.
- About **20M active subscriptions**. At ~1 KB each that is ~**20 GB**, so storage is small.
- Monthly plans mean ~670k renewals a day on average, but a **sale-day cohort renews on the same day**, causing **spikes**.
- 👉 The hard parts are **cart-path QPS**, **renewal spikes against gateway rate limits**, and **correctness**. Storage is not one of them.

---

## 3. Entities & Schema

### Ownership by service

| Service | **Owns (its own DB)** | **Holds in memory** |
|---|---|---|
| **Plan Catalog** | `plans`, `suggestion_rules` | — |
| **Suggestion** | nothing (**stateless**) | **rules + plans snapshot** |
| **Cart** | `carts`, `cart_items` | — |
| **Subscription** | `subscriptions`, `subscription_events`, `renewal_attempts`, `outbox` | — |
| **Payment** | `payments` (+ its own outbox) | — |

> ⚠️ Rules **do not** live in the Subscription DB. Suggestion is a **read-heavy, latency-critical** path. Subscription is a **money and state-transition** path. They scale and fail **independently**. (Merging Catalog and Suggestion into one service is an acceptable simplification.)

### Tables

```
plans              (plan_id, tier, version, price, currency, duration_days, benefits_json, status)
                   -- IMMUTABLE per version: a price change creates a new version

suggestion_rules   (rule_id, segment, min_amount, max_amount, plan_id, priority,
                    valid_from, valid_to, rule_set_version)

carts              (cart_id, user_id, version, subtotal, total, status)
cart_items         (cart_id, item_id, type: PRODUCT|SUBSCRIPTION, ref_id (sku|plan_id),
                    plan_version, price_snapshot, selected, suggested_by_rule_version)

subscriptions      (sub_id, user_id, plan_id, plan_version, status,
                    current_period_start, current_period_end, next_renewal_at,
                    auto_renew, mandate_id, pending_plan_id, source_order_id UNIQUE, version)
                   -- PARTIAL UNIQUE INDEX: one live sub per user
                   --   (status IN PENDING_PAYMENT, ACTIVE, RENEWAL_DUE, GRACE)
                   -- INDEX (status, next_renewal_at) for the renewal poller

subscription_events(event_id, sub_id, from_status, to_status, reason, created_at)  -- append-only audit

renewal_attempts   (attempt_id, sub_id, cycle_no, amount, plan_version, scheduled_at,
                    status: SCHEDULED|CHARGING|SUCCESS|FAILED,
                    attempt_count, next_retry_at, payment_id)
                   -- UNIQUE (sub_id, cycle_no)

outbox             (id, aggregate_id, event_type, payload, created_at, published_at)

payments           (payment_id, idempotency_key UNIQUE, amount, mandate_id, status, gateway_ref)
orders             (order_id, cart_id, cart_version, ..., UNIQUE(cart_id, cart_version))
```

### Key modelling decisions
- **The "suggested" and "selected" states live on the `cart_item`, not in `subscriptions`.** They are temporary and scoped to one cart. A subscription row is created **only at checkout**.
- **Plans are immutable per version.** Existing subscribers keep their **grandfathered price**, or move to the new version **at renewal**.
- **We never store card details.** The gateway keeps the card or UPI details and gives us a **`mandate_id`**: a token meaning "this user allowed auto-debit".
- **`subscriptions` holds current and past rows:**

| What happens | Effect on `subscriptions` |
|---|---|
| **Renewal** | **Same row.** The period dates move forward |
| **Upgrade / downgrade** | **Same row.** `plan_id` changes, and the change is recorded in `subscription_events` |
| **Expires, then the user buys again later** | **New row.** The old row stays `EXPIRED` |

There is **no separate "previous plans" table**. History comes from the old rows plus `subscription_events`. The poller never scans old rows because it uses the **`(status, next_renewal_at)` index**.

---

## 4. API Design

### Customer-facing
```http
GET   /v1/carts/{cartId}
      → { items:[..., {itemId, type:"SUBSCRIPTION", planId, tier:"GOLD", price:199,
           selected:false, savings:120}], subtotal, total, version }
      # the suggestion is EMBEDDED in the cart response, so there is no extra round trip

PATCH /v1/carts/{cartId}/items/{itemId}
      body: { selected: true, cartVersion: 17 }
      → updated cart; 409 if cartVersion is stale

POST  /v1/carts/merge                 { guestCartId }   # called once, at login

POST  /v1/checkout                    Header: Idempotency-Key
      body: { cartId, cartVersion, paymentMethodId, autoRenewConsent: true }
      → { orderId, status: PENDING|CONFIRMED, paymentRedirect? }

GET   /v1/users/me/subscription
POST  /v1/subscriptions/{subId}/cancel          # auto_renew=false, benefits continue until period end
POST  /v1/subscriptions/{subId}/change-plan     { planId }   Header: Idempotency-Key
PATCH /v1/subscriptions/{subId}                 { autoRenew: false }
```

### Internal & admin
```http
POST /internal/suggestions:evaluate  { userId, segment, eligibleSubtotal, currentPlan? } → { planId, ruleVersion }
POST /internal/subscriptions          { orderId, userId, planId, planVersion }   # idempotent on orderId
POST /internal/subscriptions/{id}/activate { paymentId }                          # conditional update
GET  /internal/entitlements/{userId}  → { tier, benefits, expiresAt }
GET  /catalog/version                 → { version: 42 }                           # polled by Suggestion pods
POST /webhooks/payments               # gateway callbacks, verified by signature
POST /admin/v1/plans, /admin/v1/suggestion-rules   # validated, versioned, audited
```

---

## 5. Simple Design (meets the functional requirements)

```
 Client (web / app)
   │  add/remove item, GET cart, toggle subscription
   ▼
┌──────────────┐  sync, 50ms timeout   ┌────────────────────┐ poll ver ┌───────────────┐
│ Cart Service │ ─────────────────────▶│ Suggestion Service │◀─────────│ Plan Catalog  │
│ (DynamoDB)   │◀── planId/price ──────│ (snapshot in RAM)  │          │ + Rules (SQL) │
└──────┬───────┘                       └────────────────────┘          └───────────────┘
       │ checkout
       ▼
┌────────────────────────┐
│ Checkout Orchestrator  │──▶ Inventory
│ (saga)                 │──▶ Order Service
│                        │──▶ Payment Service ──[rate limiter]──▶ Payment Gateway
└──────────┬─────────────┘──▶ Subscription Service (source of truth, state machine)
           │                         │ outbox ─▶ relay ─▶ Kafka
           ▼                         ▼
      Notification          Entitlement read model (Redis) ◀── delivery / pricing services
                            Renewal pollers (inside Subscription Service)
                            Reconciliation job (inside Payment Service)
```

### Suggest / re-suggest flow
1. A cart mutation reaches the **Cart Service**, which recomputes the **eligible subtotal**.
2. The Cart Service calls the **Suggestion Service** (synchronous, **50 ms timeout**, **circuit breaker**).
3. The rules engine picks **exactly one plan** (see 6.1).
4. The Cart Service **upserts the single `SUBSCRIPTION` cart item**:
   - If it is **unselected**, it is silently replaced with the new tier.
   - If the user **already selected** a tier, **user intent wins**: it is not swapped, and an "upgrade to Platinum?" nudge is shown instead. If the cart **no longer qualifies**, the item is **unselected** and the response explains why ("Gold removed: cart below ₹X").
5. The cart is saved with **`version + 1`**, and a **`CartUpdated`** event is emitted for analytics.

### Two subtle points interviewers like
- **Avoid circular thresholds.** Compute eligibility on the **product subtotal before subscription benefits, excluding the subscription item itself**. Otherwise selecting Gold gives 10% off, the cart drops below the Gold threshold, Silver gets suggested, and it **flip-flops**.
- **Current subscribers** get **no suggestion**, or only an **upgrade** suggestion.

### Toggle
`PATCH selected=true` adds the plan's **`price_snapshot`** and applies the benefit preview. The request must carry **`cartVersion`** (optimistic concurrency, section 6.2).

---

## 6. Deep Dives: Catering to Scale

### 6.1 Suggestion Service & Rules Engine

#### What "mounted in memory" means
Each pod loads the **rules and plans into RAM** as ordinary data structures:
```java
class CatalogSnapshot {
  int version;                                // e.g. 42
  Map<String, List<Rule>> rulesBySegment;     // sorted by min_amount → binary search
  Map<String, Plan> plansById;                // the plan versions these rules point to
}
AtomicReference<CatalogSnapshot> current;     // swapped when rules are updated
```
- This works **only because the data is tiny**: a few hundred rules and a handful of plans, in **kilobytes**. You would never do this with millions of rows.
- **Rules and plans are loaded together as one snapshot**, so a new rule never points to an old plan price.
- A request is entirely in memory: `subtotal → rule lookup → plan_id → plans[plan_id] → price, benefits`, with **no DB call**.
- On startup the pod **loads the snapshot before its readiness probe passes**, so it never serves traffic with no rules.

#### Hot-swapping a rule update
1. An admin publishes rule set **v42**, which is saved to the Catalog DB.
2. Each pod notices the new version (see the options below).
3. The pod **loads v42 and builds a new snapshot in the background**.
4. The pod **swaps one pointer** (`AtomicReference.set`). Requests already running finish on v41, and new ones use v42. There is **no restart and no downtime**.

#### How pods learn about updates: options and trade-offs
Rules change **rarely** (a few times a week) and are often **scheduled ahead with `valid_from`**, so a delay of up to a minute is acceptable.

| Option | How it works | Verdict |
|---|---|---|
| **Version polling** | Each pod calls `GET /catalog/version` every ~30s. If the version changed, it reloads the full snapshot | ✅ **Chosen.** Simple, robust, no extra infrastructure |
| **Config service** | etcd or Consul watch, AWS AppConfig, Spring Cloud Config | Good if the company already runs one |
| **Version-notification event** | Catalog emits `RuleSetPublished{version:42}`, and pods reload | Optional, for propagation within seconds |
| CDC + Kafka Connect | Every row change is streamed | ❌ **Overkill** |

**Why not CDC:**
- It is **heavy infrastructure** (Debezium, connectors) for a few KB of config.
- It streams **row-level changes**. An edit touching 5 rules becomes 5 events, so a pod could briefly hold a **half-applied rule set**. **Notifying with a version and then reloading the full snapshot is all-or-nothing.**
- **Kafka gotcha:** pods in the **same consumer group** split messages between them, so only **one pod** would see each update. Every pod would need its **own group**, which complicates things further.

#### Rule version stamped on the cart item
`cart_items.suggested_by_rule_version = 42` records **which rule set produced the suggestion**. It is used for:
- **Debugging:** "why did this user see Gold?"
- **A/B testing and analytics:** "did v42 lead to more subscription purchases than v41?"

#### When a cart matches multiple rules
The system always returns **exactly one** suggestion, and the choice is **deterministic**: the same cart always gets the same plan.

**Layer 1: prevent overlaps when rules are published.**
- **Half-open ranges `[min, max)`:** Silver `[1000, 2000)` and Gold `[2000, 5000)`, so ₹2000 matches **only Gold**.
- **Same segment + same priority ⇒ ranges must not overlap.** Otherwise the publish is **rejected**.

**Layer 2: resolve intentional overlaps at runtime** (e.g. a default rule plus a Diwali or new-user campaign): **filter → rank → pick one.**
1. **Filter out:** rules outside `valid_from/valid_to`, rules for a segment the user isn't in, and plans **at or below the user's current tier**.
2. **Rank:**
   1. **Most specific segment** wins ("new users in Bangalore" > "new users" > "all").
   2. **Higher `priority`** wins (campaign 100 > default 10).
   3. **Tie-break:** newest `valid_from`, then lowest `rule_id`.
3. **Pick the top rule.**

| Rule | Segment | Range | Priority | Plan |
|---|---|---|---|---|
| R1 | all | [2000, 5000) | 10 | Gold |
| R2 | new_users | [1500, 3000) | 50 | **Platinum trial** ✅ |
| R3 | all | [1000, 2000) | 10 | Silver (₹2,400 is out of range, filtered) |

*Cart ₹2,400, new user:* R1 and R2 both match. R2 is **more specific**, so **Platinum trial** is suggested. Optionally, the UI shows a "Compare plans" link listing the runners-up, but **only one plan is ever added to the cart**.

#### Scale & resilience
- **Stateless and scaled horizontally.** A lookup takes microseconds.
- **Fail open:** on timeout or an open circuit, keep the last suggestion or show none. **The cart never fails because of a suggestion.**
- **Recompute only when needed:** only when the eligible subtotal or the user's segment changes. Return "no change" when the tier band is the same, so nothing is written.
- **The current subscription** is read from the **entitlement cache**, not the Subscription DB.
- **ML personalisation (future):** a propensity score is precomputed offline into a **feature store**. The rules engine reads it as just another input, so the online path doesn't change.

---

### 6.2 Cart Service: Storage, Versioning & Multiple Devices

#### Storage choice: Redis vs DynamoDB/Cassandra
- Redis is **less durable**. Even with AOF persistence and replicas, a failover can **lose the last few writes**.
- Losing a cart is annoying but not catastrophic, which is why some companies do use Redis for carts.
- ✅ **Chosen:** **DynamoDB / Cassandra as the source of truth.** They are durable, scale horizontally and are fast enough. **Redis is only an optional read cache.**
- The subscription is **just another line item type**, so the cart's existing storage and scaling are unchanged.
- A **price snapshot and `plan_version`** are stored on the item. **Checkout revalidates them**: if the price changed, the server returns **409** with the new price and **never charges silently**.

#### Cart version: what it is
- An integer on the cart, **incremented on every change that affects contents or price**: adding or removing an item, quantity, coupon, toggling the subscription, the server swapping the suggestion, a price refresh. **Reads never change it.**
- It is the same idea as **ETag / `If-Match`**, JPA **`@Version`**, a DynamoDB **conditional write**, or Redis `WATCH` / a Lua compare-and-set. It is a **standard pattern, not specific to subscriptions**.

**What it is used for:**
1. **Preventing lost updates.** A change based on an outdated view (e.g. another device) can't silently overwrite newer data.
2. **Charging exactly what the user saw.** Checkout sends `cartVersion`. A mismatch returns **409**.
3. **Discarding stale async results.** A suggestion computed for v17 that arrives after v18 is thrown away.

#### Optimistic concurrency
- **Pessimistic:** lock first (`SELECT … FOR UPDATE`), and everyone else waits.
- **Optimistic:** take **no lock**. Detect conflicts **when writing**:
```sql
UPDATE cart SET items=:new, total=:t, version = version + 1
WHERE cart_id = 'c1' AND version = 17;
-- 1 row updated  → success (now v18)
-- 0 rows updated → conflict: retry on the server (safe operations) or return 409 (price-sensitive ones)
```
It suits carts because a cart is **almost always edited by one person**, so conflicts are rare and locks would be wasted cost.

| Operation | Client sends a version? | Why |
|---|---|---|
| Add item / increase quantity | **No** | Applied atomically to the latest cart. The result is correct in any order |
| **Toggle subscription** | **Yes** | Whether it's valid depends on the cart contents the user saw |
| **Checkout** | **Always** | The price agreed must equal the price charged |

The **server-to-DB write is always a compare-and-set**, whether or not the client sends a version.

#### Multiple devices: there is nothing to merge
- There is **one server-side cart per logged-in user**, keyed by `user_id`. Web and app only display **copies of it at some version**.
- **Every response returns the full cart and its new version**, so each action refreshes the device's view.
- Clients also **re-fetch the cart on page load, app foreground or tab focus**.

*All scenarios start like this: on the website, the user added A, B and C plus **Gold**. The server is at **v5**.*

| # | Scenario | What happens |
|---|---|---|
| 1 | Mobile removes B and C, then **checks out on mobile** | Removing them unselects Gold and suggests Silver (**v6**). Mobile checks out with v6, which matches, so the order is placed **without Gold** |
| 2 | Mobile removes items, then the user **checks out on a stale website tab (v5)** | v5 ≠ v6, so **409 + latest cart**. The website shows "Cart updated on another device", and the user re-confirms with v6 |
| 3 | Mobile **adds D**, and the stale website **adds E** | Both adds go to the **same server cart** with no version check (v6, then v7). **No merge call is needed** |
| 4 | The stale website **selects Gold again with v5** | **409**. The website refreshes, shows the current suggestion (Silver), and the user decides again |
| 5 | **Both devices press Pay** with v6 | **`UNIQUE(cart_id, cart_version)` on orders**: the second request **gets the same order back**. One order, one charge |
| 6 | **Guest cart, then login** (**the only real merge**) | The client calls `POST /carts/merge` once. The server combines the items (sums or takes the max for duplicates), re-suggests, bumps the version, and deletes the guest cart |
| 7 | Mobile **adds G while the website is on the payment page** | The order was created from a **snapshot of v6**. On success, **only the snapshot's items** are removed from the cart, so G stays for the next order |

---

### 6.3 Checkout Saga & How It Relates to Conditional Updates

#### Saga steps (orchestrated)
```
1. Validate & re-price the cart (plan_version still sellable? price lock honoured?)
2. Create Order (PENDING)              ← UNIQUE(cart_id, cart_version)
3. Reserve inventory
4. Create Subscription (PENDING_PAYMENT) ← idempotent on source_order_id
5. Payment: ONE charge for products + plan, and set up the auto-pay mandate (if consented)
6a. Success → Order CONFIRMED, Subscription ACTIVE, emit SubscriptionActivated
6b. Failure → compensate: Subscription FAILED, release inventory, Order FAILED
```
- **After payment succeeds, use forward recovery:** activation is internal and must eventually succeed, so **retry it rather than refunding**.
- **Refund only for real business failures**, e.g. a product turns out to be out of stock after the charge: refund **that line**, and keep the subscription if the user wants it.

#### Orchestration vs choreography
- ✅ **Orchestration for checkout:** many steps, compensations, timeouts, and a need for visibility. Use **Temporal / Cadence** or a home-grown **saga table** `saga(id, step, status, payload)`.
- ✅ **Choreography (events) for lifecycle side effects:** notifications, analytics, entitlement updates. Nothing needs to wait for them.

#### Saga vs conditional update: different levels, used together

| | **Conditional update** | **Saga** |
|---|---|---|
| Scope | **One row** in **one service's own DB** | **Many steps** across **many services** |
| Question it answers | "Is this state change valid now, and has it already happened?" | "Which step is next? If one fails, what do we undo?" |
| Gives you | **Local atomicity, idempotency, protection against races** | **Coordination, retries, compensation, progress tracking** |

- The saga **retries steps**, so a step can run **at least once**. Conditional updates **make those retries safe**:
  - **The orchestrator crashes** after sending "activate" and retries. The second `UPDATE … WHERE status='PENDING_PAYMENT'` matches **0 rows**. The service sees the row is **ACTIVE with the same `payment_id`** and returns success, so there is no double activation.
  - **The webhook and the reconciliation job race** to activate. Only one update can match.
  - **A late success after a timeout:** compensation already set the subscription to FAILED, so activate matches 0 rows and the service returns a **conflict**. The saga then decides explicitly: refund, or reactivate deliberately.
- Conditional updates alone **can't** know that a payment was captured in another service while inventory release failed in a third. **The saga remembers the overall progress.**

> 💡 **The saga makes sure every step eventually happens or is undone. Conditional updates make sure each step happens at most once and only from a valid state. Together they give "effectively once" across services, without a distributed transaction.**

---

### 6.4 Subscription Data Store, State Machine & Outbox

#### Store
- ✅ **SQL (MySQL/Postgres)**: we need **transactions, unique constraints and conditional updates**.
- **Sharded by `user_id`**: all of a user's rows sit on one shard, so the **"one live subscription per user" partial unique index is enforced locally**. Each shard carries only part of the load, and the renewal pollers run **per shard in parallel**.
- `subscription_events` is **append-only** and **partitioned by month**. Cold partitions are archived.

#### State machine
```
PENDING_PAYMENT ──pay ok──▶ ACTIVE ──T-48h──▶ RENEWAL_DUE ──charge ok──▶ ACTIVE (new period)
      │                       │                     │
   pay fail                cancel                charge fail
      ▼                       ▼                     ▼
   FAILED         ACTIVE(auto_renew=false)       GRACE ──retries exhausted──▶ EXPIRED
                              │ period end         │ retry ok → ACTIVE
                              ▼
                           EXPIRED
```

| From | Event | To | Triggered by |
|---|---|---|---|
| — | checkout started | `PENDING_PAYMENT` | Checkout saga |
| `PENDING_PAYMENT` | payment succeeded | `ACTIVE` | `PaymentSucceeded` event |
| `PENDING_PAYMENT` | payment failed / timeout | `FAILED` (end) | Payment event or saga |
| `ACTIVE` | 48h before the period ends, auto-renew on | `RENEWAL_DUE` | Renewal poller 1 |
| `RENEWAL_DUE` | charge succeeded | `ACTIVE` (new period) | Payment event |
| `RENEWAL_DUE` | charge failed | `GRACE` | Payment event |
| `GRACE` | a retry succeeded | `ACTIVE` | Payment event |
| `GRACE` | retries used up | `EXPIRED` (end) | Retry poller |
| `ACTIVE` | the user cancels | `ACTIVE` with `auto_renew=false` | User API |
| `ACTIVE` (auto-renew off) | the period ends | `EXPIRED` (end) | Expiry poller |

- **Every transition is a guarded conditional update:**
  ```sql
  UPDATE subscriptions SET status='ACTIVE', version=version+1, ...
  WHERE sub_id=? AND status='RENEWAL_DUE';   -- 0 rows → invalid or duplicate, ignore
  ```
- **GRACE:** benefits continue for a few days while retries run (a business choice).
- **Upgrade:** takes effect **immediately** with a **prorated charge**. **Downgrade:** **scheduled for period end** via `pending_plan_id`.

#### Transactional outbox: why and how
After a status change we must tell other services (Entitlement, Notification) through Kafka. But **a DB write and a Kafka publish can't be one atomic operation**:
- If we **commit to the DB and then crash before publishing**, the **event is lost**: the user is ACTIVE, but the entitlement cache never learns it.
- If we **publish first and then the commit fails**, the **event is fake**: the cache says Gold, but the DB doesn't.

✅ **Fix:** write the event as a **row in `outbox` in the same transaction** as the state change:
```sql
BEGIN;
  UPDATE subscriptions SET status='ACTIVE' ... WHERE status='PENDING_PAYMENT';
  INSERT INTO subscription_events (...);                         -- history
  INSERT INTO outbox (event_type, payload) VALUES ('SubscriptionActivated', {...});
COMMIT;   -- all three are saved, or none
```
- A **relay** (Debezium reading the DB log, or a small poller) publishes outbox rows to Kafka. If it crashes, it publishes again later, which is **at-least-once** delivery.
- **Consumers dedupe by `event_id`.**
- **Rule: a service never publishes to Kafka directly. It only writes to its outbox.**

---

### 6.5 Renewal Pipeline (the real hotspot)

Renewals are anniversary-based, but a **sale-day cohort renews on the same day a year later**, which can mean millions within hours.

#### "Don't cron-scan" means index-driven, continuous, batched polling
- ❌ **Not this:** one midnight job that scans the whole table at once.
- ✅ **This:** workers that **run continuously** (every few seconds) and use the **`(status, next_renewal_at)` index**, working in **batches**:
```sql
SELECT sub_id FROM subscriptions
WHERE status='ACTIVE' AND auto_renew AND next_renewal_at <= now() + interval '48h'
LIMIT 500 FOR UPDATE SKIP LOCKED;
```
- **`LIMIT 500` is the batch size, not the total:**
  ```
  loop:
    pick 500 due rows → process them (they leave ACTIVE, so they won't be picked again)
    fewer than 500 returned → sleep, then poll again; otherwise fetch the next batch immediately
  ```
- **Small batches** keep transactions short and hold few locks.
- **`SKIP LOCKED`** lets **several workers poll the same shard in parallel** without picking the same rows.

#### `renewal_attempts`
- A table in the **Subscription DB, on the same shard** as the subscription. It holds **one row per billing cycle being renewed**: amount, plan version, scheduled time, status, retry count, `payment_id`. **It holds no card data.**
- **`cycle_no`** says which billing period is being renewed: the first renewal is 1, the next is 2, and so on.
- **Why `UNIQUE(sub_id, cycle_no)`:** Kafka can **deliver a message twice** and workers can **crash and retry**. Without the constraint, the user could be **charged twice for the same month**. A duplicate insert fails, so the duplicate work is skipped.
- **Payment idempotency key** = `sub_id:cycle_no:attempt_no`. The **same key** is used if the same attempt is retried, and the gateway ignores the duplicate. A **new `attempt_no`** is used for a deliberate retry after a real failure, because some gateways cache the failed result for a reused key.

#### Two pollers, and an outbox instead of publishing to Kafka directly
> Correction to the first draft: **the poller does not publish to Kafka directly.** Kafka only ever gets events **from the outbox**.

**Poller 1 (T-48h), on `subscriptions`:**
```sql
BEGIN;
  UPDATE subscriptions SET status='RENEWAL_DUE' WHERE sub_id=? AND status='ACTIVE';
  INSERT INTO renewal_attempts (sub_id, cycle_no, amount, scheduled_at=period_end, status='SCHEDULED');
  INSERT INTO outbox ('RenewalDue', {...});
COMMIT;
```
→ Notification sends the **pre-debit notice**. **RBI e-mandate rules (UPI Autopay / card mandates) require a notice at least 24h before an auto-debit**, which is why it's split into two stages: **notify at T-48h, debit at T**. This also spreads the load.

**Poller 2 (at T, and for retries), on `renewal_attempts`:**
- It picks attempts that are `SCHEDULED` with `scheduled_at <= now`, **or** `FAILED` with `next_retry_at <= now` and `attempt_count < max`.
- In one transaction: attempt → `CHARGING`, plus outbox `ChargeRequested`.

#### Rate limiter: where it sits
- **Between our Payment Service and the external payment gateway** (Razorpay, Juspay, a bank).
- The gateway allows only so many requests per second, and a renewal spike would exceed that and get rejected.
- Before each call, the Payment Service takes a token from a **shared token bucket in Redis** (shared because there are many worker pods). If no token is free, the call **waits**. **The spike is smoothed out** instead of hitting the gateway at once. Add **jitter** too.

#### Reconciliation job
- A **periodic job that compares our records with the gateway's** and fixes mismatches.
- Example: we sent a charge but **the webhook never arrived**, so the payment is stuck in `PENDING`. Every few minutes the job finds `PENDING` payments older than ~30 minutes, **asks the gateway for the status**, updates the record, and the normal events flow on from there.
- There is also a **daily settlement reconciliation**: the gateway's settlement report is matched line by line against our ledger.

#### Dunning
After a failure: **GRACE**, **exponential-backoff retries** (e.g. days 1, 3, 5), a **"update your payment method"** notification each time, and finally **EXPIRED**.

#### Is anything deleted after success?
- **No. Financial records are never deleted** (invoices, refunds, disputes, support, regulatory retention). A successful attempt stays `SUCCESS` and **doubles as the record that the cycle was paid**.
- **Outbox rows** are the only ones cleaned up, a few days after they are published.
- Old `renewal_attempts` and `subscription_events` are **partitioned monthly and archived** to cold storage.

---

### 6.6 Entitlement Read Path (highest read QPS)
- Delivery, pricing and checkout ask "is this user Gold?" on nearly every request.
- ✅ A **Redis read model**, `user_id → {tier, benefits, expires_at}`, built from the `SubscriptionActivated / Renewed / Expired / Cancelled` events.
- **Readers check `expires_at > now` themselves**, so access ends on time **even if the expiry event arrives late**.
- On a cache miss, fall back to the Subscription Service and **backfill** the cache. Optionally put the tier in **JWT / session claims** with a short TTL.

---

### 6.7 Microservice Split

| Service | Owns | Why it is separate |
|---|---|---|
| **Plan Catalog + Rules** | Plans, rules, versions | Admin-driven, read-heavy, changes rarely |
| **Suggestion** | Stateless evaluation | **Hot-path QPS**, scales independently, A/B experiments |
| **Cart** (existing) | Cart and line items | Already exists, just gets a new item type |
| **Checkout Orchestrator** | Saga state | Coordinates Cart, Order, Payment and Subscription |
| **Subscription** | **State machine, source of truth**, renewal pollers | Strong consistency, audit |
| **Payment** (existing) | Payments, rate limiter, reconciliation | Idempotent gateway access |
| **Entitlement** | Read model | Very high reads, eventually consistent |
| **Notification** (existing) | — | Reused |

**If asked to simplify:** merge Suggestion with Catalog, and run renewal as a module inside the Subscription Service with its own worker pool.

---

### 6.8 Failure Scenarios

| Scenario | Handling |
|---|---|
| Suggestion service down | **Fail open**: the cart shows no suggestion |
| Payment succeeded, activation crashed | Saga **forward recovery** (retry), idempotent on `orderId` |
| Webhook lost | **Reconciliation job** polls the gateway |
| Duplicate Kafka message | Consumers **dedupe by `event_id`**, and transitions are **conditional** |
| Renewal of the same cycle triggered twice | **`UNIQUE(sub_id, cycle_no)`** |
| Same charge sent twice | **`UNIQUE(idempotency_key)`** on payments, and the same key goes to the gateway |
| User double-clicks checkout / pays on two devices | **Idempotency-Key** and **`UNIQUE(cart_id, cart_version)`** return the same order |
| Stale device acts on an old cart | **`cartVersion` mismatch → 409 + latest cart** |
| Plan price changed while in the cart | Revalidate at checkout and return **409** with the new price |
| Two devices buy plans at the same time | **Partial unique index**: one wins, the other gets an error or a refund |
| DB commit and event publish disagree | **Transactional outbox** |
| Renewal spike exceeds gateway limits | **Token-bucket rate limiter** + jitter |

### 6.9 Metrics
- **Suggestion:** attach rate per tier and per rule version, p99 latency, fail-open rate
- **Renewals:** success rate on the first attempt and after dunning, gateway error rate
- **Platform:** count of stuck sagas, entitlement cache hit ratio, outbox lag

---

## 7. End-to-End Flows (stitched together)

### Flow A: First purchase
```
1. User clicks Pay (cartVersion=6, consented to auto-pay)
2. Checkout saga:
   a. Create Order (PENDING)                         UNIQUE(cart_id, cart_version)
   b. Subscription Service: INSERT subscription (PENDING_PAYMENT, source_order_id=O1)
   c. Payment Service: one charge for products + plan, and set up the mandate
3. Gateway → webhook → payments = SUCCESS (+ mandate_id)
   → Payment outbox → Kafka "PaymentSucceeded"
4. Subscription Service, in ONE transaction:
     PENDING_PAYMENT → ACTIVE; period_start=now; period_end=now+30d; next_renewal_at=period_end
     save mandate_id; history row; outbox "SubscriptionActivated"
5. Relay → Kafka → Entitlement (Gold until period_end), Notification ("Welcome")
```

### Flow B: Renewal
```
T-48h  POLLER 1 (subscriptions: ACTIVE, auto_renew, next_renewal_at <= now+48h)
       txn: ACTIVE → RENEWAL_DUE; INSERT renewal_attempt(cycle n, SCHEDULED, scheduled_at=T);
            outbox "RenewalDue" → Notification sends the pre-debit notice

T      POLLER 2 (renewal_attempts: SCHEDULED and scheduled_at <= now)
       txn: attempt → CHARGING; outbox "ChargeRequested" {key=sub:cycle:attempt, mandate_id, amount}
       Payment Service: INSERT payments (UNIQUE idempotency_key) → rate limiter → gateway debit
       Webhook → payments SUCCESS → outbox → Kafka "PaymentSucceeded"
       Subscription Service, in ONE transaction:
         attempt → SUCCESS (payment_id); RENEWAL_DUE → ACTIVE
         period_start=old end; period_end += 30d; next_renewal_at = new period_end
         history row; outbox "SubscriptionRenewed" → Entitlement extends expires_at; Notification sends a receipt
```

### Flow C: The renewal charge fails
```
"PaymentFailed" → txn: attempt FAILED, attempt_count++, next_retry_at = now + backoff
                       RENEWAL_DUE → GRACE (benefits continue); outbox "RenewalFailed" → notify user
POLLER 2 picks FAILED attempts with next_retry_at <= now and attempt_count < 3 → CHARGING (new attempt_no)
Retry succeeds   → GRACE → ACTIVE
Retries used up  → GRACE → EXPIRED; outbox "SubscriptionExpired" → Entitlement removes Gold
```

### Flow D: Cancel and expiry
```
User cancels  → auto_renew=false (stays ACTIVE until period_end); Poller 1 skips it
EXPIRY POLLER → ACTIVE (auto_renew=false, period_end <= now) → EXPIRED; outbox → Entitlement
(Entitlement also checks expires_at itself, so access ends on time even if this runs late)
```

---

## 8. Design Decisions & Trade-offs (summary)

| Decision | ✅ **Chosen** | Alternatives considered | Why |
|---|---|---|---|
| Where the suggestion is computed | **Separate stateless Suggestion Service** | Inside Cart; inside the Subscription Service | Hot-path QPS, independent scaling, A/B tests. Keeps the money path isolated |
| Rule storage at runtime | **In-memory snapshot (rules + plans)** | DB or Redis lookup per request | Data is KB-sized, gives microsecond lookups and no DB on the hot path |
| Rule propagation | **Version polling + atomic snapshot swap** | CDC + Kafka; push via a config service | Rules change rarely. Simple, all-or-nothing, no consumer-group pitfalls |
| Rule conflicts | **Validate on publish + filter → rank → pick one** | First match; highest tier wins | Deterministic and explainable |
| Eligibility base amount | **Product subtotal before benefits** | Final total | Avoids flip-flopping between tiers |
| Suggested/selected state | **On the cart item** | Rows in `subscriptions` | Temporary, scoped to one cart. Keeps the subscriptions table clean |
| Cart store | **DynamoDB / Cassandra** (+ optional Redis cache) | Redis as the source of truth | Durability on failover |
| Cart concurrency | **Optimistic (`version`)** | Pessimistic locks | Single-user, low-contention data |
| Multiple devices | **One server cart; version check on price-sensitive actions** | Separate carts per device + merge | No merge logic. Stale devices get a 409 |
| Duplicate orders | **`UNIQUE(cart_id, cart_version)`** + Idempotency-Key | — | Two devices or double clicks produce one order |
| Checkout coordination | **Orchestrated saga** | Choreography; 2PC | Visibility, compensation, timeouts. 2PC isn't feasible across services |
| After payment succeeds | **Forward recovery** | Refund on any failure | Activation is internal and should eventually succeed |
| Subscription store | **SQL sharded by `user_id`** | NoSQL | Transactions, unique constraints, conditional updates |
| Publishing events | **Transactional outbox** | Write to DB then publish to Kafka | No lost or fake events |
| Renewal trigger | **Continuous index-driven batched pollers + `SKIP LOCKED`** | Midnight cron full scan; Kafka delayed messages | Smooth load, parallel workers, simple |
| Renewal stages | **Notify at T-48h, debit at T** | Single-step debit | RBI pre-debit notice requirement. Spreads the load |
| Renewal dedupe | **`UNIQUE(sub_id, cycle_no)` + payment idempotency key** | — | No double charges |
| Gateway protection | **Token-bucket rate limiter (Redis) in the Payment Service** | Unbounded calls | Respects gateway limits during spikes |
| Lost webhooks | **Reconciliation job** | Trust the webhooks | Webhooks can be lost |
| Benefit checks | **Redis entitlement read model with `expires_at`** | Calling the Subscription Service every time | Very high read QPS. Expiry correctness doesn't depend on events |
| Old records | **Never delete. Partition and archive** | Delete after success | Audit, disputes, compliance |

---

## 9. Interview One-Liners
- **Suggestion:** "Rules are small and rarely change, so each pod caches a **versioned snapshot of rules and plans** in memory, **polls the version**, and **swaps it atomically**. The cart **fails open** if suggestion is down."
- **Rule conflicts:** "Rule sets are **validated on publish**. Intentional overlaps resolve by **specificity, then priority, then a fixed tie-break**, so the same cart always gets **one deterministic** suggestion."
- **Cart version:** "**One server cart per user.** Every change bumps the **version**. **Price-sensitive actions carry the version**, and a mismatch returns **409 with the latest cart**."
- **Saga vs conditional update:** "The **saga** makes sure every step **eventually happens or is undone**. **Conditional updates** make sure each step happens **at most once, from a valid state**."
- **Outbox:** "State change, history and event are written in **one transaction**. A relay publishes **at-least-once**, and consumers **dedupe**."
- **Renewal:** "**Index-driven batched pollers** with `SKIP LOCKED`. **Notify at T-48h, debit at T**. **`UNIQUE(sub_id, cycle_no)`** plus **idempotent payments**, a **rate limiter** in front of the gateway, and **reconciliation** for lost webhooks."
- **Standout points:** the **circular-threshold fix**, keeping **suggestion state on the cart**, **forward recovery after payment**, **RBI pre-debit two-stage renewal**, and **entitlement checks against `expires_at`**.
