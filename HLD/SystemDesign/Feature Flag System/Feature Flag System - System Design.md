# Feature Flag System — System Design

Dec 4, 2026 · @Shreesh Swaraj

> **Diagrams:** every diagram is drawn in Mermaid, which renders in GitHub, GitLab, Obsidian, Notion and VS Code (with a Mermaid extension).

## 0. The question

Design an in-house feature flag system for a single large consumer app (PhonePe): **a flag change must reach millions of users almost instantly**, flags support **percentage rollouts**, and **the services that check flags must not get slower**.

The two posts combine into one question:

- **[PhonePe design round](https://leetcode.com/discuss/post/8566190/phonepe-yoe-5-by-kt13-ervj/)** — design a feature-flag-style system for PhonePe where any flag change shows up for millions of users instantly. The candidate was rejected mainly on this round.
- **[Design feature flag system](https://leetcode.com/discuss/post/1538592/design-feature-flag-system-by-tzookb-9eli/)** (asked in two interviews) — constraints:
  - At most **a few thousand features** (flags).
  - Features target **a percentage of the audience**, e.g. 30% see the new checkout flow.
  - **No added latency** for the services that use the flags.
  - When a feature's percentage changes, **it must apply to both existing and new audience**.

The second post's page blocked automated reading, so its requirements are taken from the search listing of the post, which shows the full list above.

Assumptions to state up front (confirm with the interviewer): PhonePe is one tenant with many internal teams; clients are the Android/iOS apps plus hundreds of backend microservices; "instantly" means a few seconds for users with the app open.

### 0.1 Refined question — the hard SDE2 version

> Design an in-house feature flag platform for a UPI payments app with tens of millions of daily active users and hundreds of backend microservices. Teams roll features out by percentage and by user attributes. A flag change — especially a kill switch on a payment flow — must take effect within a few seconds for users who already have the app open, and for every backend service. Flag checks must add no measurable latency to payment APIs. The system must stay safe when the app is offline, when a data centre is lost, and when the flag system itself is down.

On top of the base question, expect the interviewer to push on these. The **must-handle** ones decide the hire; the **stretch** ones separate a strong SDE2.

| # | Complexity the interviewer adds | Why it is hard | Level |
| --- | --- | --- | --- |
| C1 | **Ramp up and ramp down.** 30% → 50% must keep the original 30%; 50% → 30% must remove exactly the users added last. | Naive random assignment or re-salting reshuffles everyone. | Must-handle |
| C2 | **Mid-transaction change.** A user is on the new checkout screen when the flag flips. | Switching flows halfway through a payment can double-charge or break the flow. | Must-handle |
| C3 | **App and backend disagree.** The app shows the new checkout, but the payments service still thinks the flag is off (or the reverse). | App and services receive changes through different paths at slightly different times. | Must-handle |
| C4 | **Stale or offline apps and the kill switch.** A phone was offline or backgrounded and never got the push, then calls the killed API. | Push alone cannot guarantee the kill switch on a payments path. | Must-handle |
| C5 | **Targeting on server-only attributes.** e.g. KYC tier, merchant category, risk segment — data the phone does not have and must not see. | Forces server-side evaluation with a user-attribute lookup, without adding latency. | Must-handle |
| C6 | **Identity change.** A user opens the app logged out (device ID) and then logs in (user ID). | The bucketing key changes, so the user can jump in or out of a rollout. | Stretch |
| C7 | **Multivariate weights.** A/B/C test at 34/33/33, later moved to 50/25/25. | Changing weights must move the fewest users between variants. | Stretch |
| C8 | **Prerequisite flags.** Flag B only applies when flag A is on. | Needs evaluation order and cycle detection at save time. | Stretch |
| C9 | **Reconnect storm.** A gateway deploy or DC failover drops millions of connections at once. | Everyone reconnecting together can take down the gateways and the config API. | Must-handle |
| C10 | **Multi-data-centre.** PhonePe runs across data centres; one can be lost. | Changes must reach every DC; a partitioned DC must not serve flags that are dangerously stale. | Stretch |
| C11 | **Safe rollouts.** Scheduled ramps (10% → 25% → 50%) and automatic rollback when payment success rate drops. | Ties the flag system to metrics and requires guardrails on who can change payment flags. | Stretch |
| C12 | **Exposure logging.** Record which variant each user actually saw, for analysis and debugging. | Very high event volume; must never slow down evaluation. | Stretch |

Each complexity is answered in the deep dives (§7) and tagged with its number.

## 1. Solution at a glance

**Ship the whole ruleset (a few MB) to every process that needs it, evaluate locally, and push changes through one durable pipeline.** Services evaluate in-process with zero network calls; apps hold an SSE connection to a gateway that evaluates for them and pushes only changed answers.

1. **One durable write path.** Flag Service saves each change with a version and an outbox row in one database transaction. A relay moves outbox rows into Kafka, so **a saved change can never be lost on the way out**.
2. **Read path 1 — backend services.** An in-process SDK holds all rules in memory, swaps them atomically on each change, and answers flag checks in microseconds. **No flag check ever leaves the process.**
3. **Read path 2 — the app.** Apps connect over Server-Sent Events to a gateway tier. Each gateway keeps every connected device's context and the full ruleset, re-evaluates its own devices on a change, and pushes only the answers that changed. **Apps never see rules.**
4. **Deterministic rollouts.** A user's bucket is a hash of (flag, salt, user). **Ramps keep existing users and add new ones; ramp-downs remove the newest first.**
5. **Safety nets for payments.** **The backend enforces critical flags itself**, so an app that missed a push still cannot use a killed flow. Every client keeps last-known values and code defaults, so **an outage of the flag system never breaks payments**.

The design is deliberately small: **one stateful tier (gateways)**, and everything else stateless or off-the-shelf (PostgreSQL, Kafka). Section 6 defends each choice.

## 2. Requirements

### 2.1 Functional

1. **Manage flags.** Teams create, edit and archive flags in their own namespace (e.g. `payments.new_checkout`). Each flag has a key, variants (boolean or multivariate), a default, optional targeting rules (app version, platform, city, user segment, employee allow-list), and a percentage rollout.
2. **Percentage rollout.** Serve a flag to X% of users (e.g. 30% get the new checkout), stable per user.
3. **Change the percentage and have it apply to existing and new audience.** Ramping 30% → 50% must reach users who are already in the app, not only new sessions; users already in the 30% stay in.
4. **Kill switch.** One action turns a feature off for everyone within seconds.
5. **Backend evaluation.** Any PhonePe service can ask "is flag F on for user U?" with no extra network call.
6. **App evaluation.** The PhonePe app gets its flag values at launch and receives changes live while open.
7. **Audit and rollback.** Every change is versioned with who/when/why; any earlier version can be restored. Optional: approval for flags on payment paths.
8. **Safe defaults.** If the flag system is unreachable, apps and services keep working on last-known values or code defaults.

Plus the added complexities C1–C12 from §0.1.

### 2.2 Non-functional

| Requirement | Target | Drives |
| --- | --- | --- |
| Evaluation latency (backend) | **In-process, microseconds; zero network calls per check** | In-process SDK holding the full ruleset |
| Propagation | **Seconds** to connected apps and to all services | Push (SSE / stream), not polling |
| Scale | Few thousand flags; tens of millions of connected devices at peak; thousands of service pods | Horizontally scaled gateway tier |
| Durability | **A saved change is never lost before delivery** | Transactional outbox + Kafka |
| Availability | **Flag system outage must never break payments** | Local caches + defaults; availability over consistency |
| Consistency | Eventual but monotonic; same user gets same answer on app and backend | Versions everywhere; one shared hash function |
| Determinism | Stable bucketing across devices, restarts and ramps | Hash of (flag, salt, user_id) |
| Security | App never sees targeting lists or unreleased flag names; only authorised teams change flags | Server-side evaluation for the app; RBAC + audit |

## 3. Estimations (brief)

**Data is tiny and writes are rare; the load is fan-out to connected devices** and per-request evaluations inside services — and the latter is free because it is local.

| Quantity | Rough value (assumption) | Takeaway |
| --- | --- | --- |
| Flags | A few thousand × ~1 KB of rules | **Whole ruleset is a few MB — ship it to every process.** |
| Flag changes | A handful per minute | One relational DB primary is plenty. |
| Connected devices at peak | Tens of millions | Spread over many gateway nodes, each holding hundreds of thousands of SSE sockets. |
| Flag checks in services | Very high (every request may check several flags) | **Must be in-process**; any network hop here would add latency to payments. |
| Fan-out per change | Up to every connected device | Parallel across gateways; a ramp from 30% → 50% only messages the ~20% whose answer changed. |

## 4. API and data model

Three APIs for three audiences: teams change flags (**Admin API**), backend services pull and stream the full ruleset (**Config API**), and phones get only their own evaluated answers (**Client API**).

### 4.1 Admin API (control plane)

| Call | Purpose |
| --- | --- |
| `POST /flags` | Create a flag in a team namespace: variants, default, rules, rollout, `bucket_by`, `criticality`. |
| `PUT /flags/{key}` + `expected_version` | **Versioned save (compare-and-set)**; 409 if someone saved first. |
| `POST /flags/{key}/kill` {mode: `block_new` \| `abort_inflight`} | Kill switch. Mode decides what happens to in-flight transactions (C2). |
| `POST /flags/{key}/schedule` | Scheduled ramp steps (C11). |
| `POST /changes/{id}/approve` | Second approver for flags tagged `payments-critical` (C11). |
| `GET /flags/{key}/versions`, `POST /flags/{key}/rollback?to=v` | Audit and rollback (rollback = save old snapshot as a new version). |

### 4.2 Config API (backend SDKs, internal)

| Call | Purpose |
| --- | --- |
| `GET /config/snapshot` + `If-None-Match: <config_version>` | Full ruleset (few MB, compressed). 304 if unchanged. Cacheable by version. |
| `GET /config/stream?since=<config_version>` (SSE) | Rule-change events, plus heartbeats carrying the latest `config_version` so a gap can be detected. |

### 4.3 Client API (PhonePe app)

| Call | Purpose |
| --- | --- |
| `GET /v1/flags/stream` (SSE), auth token + app version, platform, device_id, last `config_version` | Opens the stream. First event = all evaluated values; then only changed values. |
| `GET /v1/flags` + `If-None-Match` | Plain fetch on app launch / foreground, when SSE is not yet up. |
| Every backend response | May carry `X-Flags-Version`; if newer than the app's, the app refreshes (C3, C4). |

**The app sends no server-only attributes**; the server resolves those from the user ID in the token (C5).

### 4.4 Data model

PostgreSQL/MySQL as the source of truth — a few thousand flags and rare writes do not need anything bigger.

| Table | Key | Main columns |
| --- | --- | --- |
| `flags` | flag_key | namespace, owner_team, variants, default, rules (JSON), rollout, salt, bucket_by, prerequisites, criticality, kill_mode, max_staleness, version |
| `flag_versions` | (flag_key, version) | full snapshot, changed_by, reason, approved_by, config_version, created_at — **append-only** |
| `config_sequence` | single row | global `config_version`, incremented in every save transaction |
| `outbox` | id | flag_key, version, config_version, payload, published |
| `schedules` | id | flag_key, run_at, target change, status |
| `segments` | segment_id | definition (rule) or reference to a precomputed list (C5) |

Two version numbers, two jobs:

- **Per-flag `version`** — compare-and-set on saves and dedupe of a single flag's events.
- **Global `config_version`** — one counter for the whole ruleset. It names a snapshot (`If-None-Match`), lets a client say "I am at 9,041", and lets heartbeats reveal missed events. It also makes multi-flag changes atomic (C8): flags saved in one transaction share one `config_version`.

### 4.5 What a flag looks like

Each flag is one JSON document, stored in the `rules` column of `flags` (source of truth) and copied into memory in the Config API, every service SDK and every gateway. "Rules" in this doc loosely means this whole document; strictly, the `rules` array is just the targeting part.

```json
{
  "key": "payments.new_checkout",
  "version": 13,
  "audience": "both",
  "variants": { "on": true, "off": false },
  "salt": "payments.new_checkout",
  "bucket_by": "user_id",
  "killed": false,
  "kill_mode": "block_new",
  "criticality": "payments-critical",
  "rules": [
    { "if": [{ "attr": "user_id", "op": "in", "values": ["u123", "u456"] }],
      "serve": "on" },
    { "if": [{ "attr": "app_version", "op": ">=", "value": "6.2.0" },
             { "attr": "kyc_tier", "op": "=", "value": "full" }],
      "rollout": { "on": 30, "off": 70 } }
  ],
  "fallthrough": "off"
}
```

In plain English: QA users u123 and u456 always get it; otherwise, users on app 6.2.0+ with full KYC get it 30% of the time by hash; everyone else gets "off".

Key fields:

- **`audience`** — `server`, `client` or `both`. Service SDKs evaluate `server` and `both`; gateways evaluate only `client` and `both` and send answers to phones. **Server-only flags never leave the backend.**
- **`killed`** — **the kill switch is a separate field, not an edit to `rules`.** Un-killing restores the exact targeting the flag had, because the rules were never touched.
- **Rules belong to a flag, never to a device.** Different users get different answers because the same rules are evaluated against different contexts. Per-user targeting uses small inline lists (capped at a few thousand IDs) or **segments**: the rule says `segments contains "high_value"`, and who is in the segment is stored per user in the attribute service. So the ruleset stays a few MB however many users you target.

### 4.6 How versioning works

**A change creates a new version number for the whole flag set, but never copies all the flags.**

| Counter | Scope | Increments when | Used for |
| --- | --- | --- | --- |
| Flag `version` | One flag | That flag changes | Compare-and-set between admins; dropping duplicate events |
| `config_version` | Whole flag set | Any save (+1 per transaction) | Naming "the state of all flags right now"; client resume and status |

What one save writes, in one transaction: `config_sequence` 9041 → 9042; the changed flag's row updated; **one** `flag_versions` row with that flag's new config tagged 9042; one outbox row. The other flags are untouched.

| config_version | Change | Rows written |
| --- | --- | --- |
| 9042 | new_checkout → 50% | 1 history row |
| 9043 | upi_lite killed | 1 history row |
| 9044 | new_checkout → 70% | 1 history row |
| 9045 | rollback new_checkout to its 9042 state | 1 history row (a new version; history is never rewritten) |

- **"Snapshot 9042" is logical** — every flag at its latest state as of 9042. Full snapshots exist only in memory and caches: the Config API applies each change by building a new map that reuses every unchanged flag object (a few thousand pointers, not a data copy), and serializes and caches the snapshot per version for downloads. On a cold start it rebuilds from the `flags` table.
- **No gaps, correct order** — `config_version` comes from a **single-row counter updated inside the save transaction, not a database sequence**. A rolled-back save rolls back the increment, and saves queue on the row lock, so version order always matches commit order. Fine at this write rate.
- **Service SDKs** store their current version, apply only newer events, resume with `stream?since=N`, and report their version as a metric ("98% of pods on 9044").
- **Apps** store the version their answers are valid for. Because gateways push only changes that affect a device, an app may jump from 9041 to 9044; the heartbeat confirms its answers are current as of 9044. Apps send their version on reconnect and in `X-Flags-Version` on API calls.

## 5. High-level design

**One durable write path (Flag Service → DB + outbox → Kafka) feeds two read paths: in-process SDKs inside every backend service, and a gateway tier** that holds the app's SSE connections and evaluates for each device. Both read paths hold the entire ruleset in memory because it is only a few MB.

### 5.1 Architecture

*HLD · one write path, two read paths*

```mermaid
flowchart TB
    subgraph WRITE["WRITE PATH"]
        Admin["Admin console<br/>teams, approvals<br/>kill, schedule"] --> FS["Flag Service<br/>RBAC, validation<br/>versioned CAS save"]
        Guard["Guardrails<br/>scheduled ramps<br/>auto-kill on metrics"] -- "calls API" --> FS
        FS --> DB[("PostgreSQL<br/>flags + history<br/>outbox (same txn)")]
        DB --> Relay["Outbox relay<br/>reads outbox rows<br/>publishes changes"]
        Relay -- "publish" --> Kafka[["Kafka<br/>mirrored to each DC"]]
    end
    subgraph READ["READ PATHS"]
        Cfg["Config API<br/>snapshot by config_version<br/>+ rule-change stream"]
        GW["Gateways (SSE)<br/>hold app sockets + device contexts<br/>all rules in memory<br/>re-evaluate own devices, push diffs"]
        Svc["Backend services<br/>in-process SDK<br/>all rules in memory<br/>enforce critical flags"]
        Attr["User Attribute Svc<br/>KYC tier, segments<br/>behind a cache"]
        LB["Load balancer"]
        Edge["LB + API gateway<br/>auth, rate limit, routing<br/>adds user attributes"]
        Apps["PhonePe apps<br/>get evaluated answers only"]
    end
    Kafka -- "broadcast to every consumer" --> Cfg
    Kafka -- "broadcast to every consumer" --> GW
    Cfg -- "snapshot + stream" --> Svc
    GW -- "attributes" --> Attr
    LB -- "SSE" --> GW
    Apps --> LB
    Apps -- "APIs" --> Edge
    Edge --> Svc
```

Every change takes one durable path into Kafka, then reaches backend services through the Config API stream and open apps through the gateways. The API edge attaches server-only attributes so services evaluate locally; exposure events (not drawn) flow asynchronously from SDKs and gateways to Kafka.

### 5.2 Components

| Component | What it does | Why this choice |
| --- | --- | --- |
| Admin console + **Flag Service** | CRUD, validation (rule syntax, prerequisite cycles), RBAC, approvals, versioned compare-and-set saves | Single place to enforce safety on payment flags. |
| **PostgreSQL** | flags, history, `config_sequence`, outbox — all written in one transaction | Rare writes, small data, need transactions. |
| **Outbox relay** (poller or CDC) | Publishes each committed change to Kafka at least once | **Removes the DB-then-Kafka dual write; no lost changes.** |
| **Kafka** `flag-changes` topic | Durable, ordered (single partition is enough at this write rate), replayable change log; mirrored to every DC | Recovering consumers catch up from an offset. |
| **Config API** | Serves the full snapshot by `config_version` (cached in memory and at a CDN/edge cache) and streams rule changes to SDKs | Cheap bootstrap; absorbs reconnect storms with 304s. |
| **In-process SDK** (in every backend service) | Holds an immutable in-memory copy of all rules; evaluates locally; swaps to a new copy atomically on each change | **Zero network calls per check — meets "no added latency".** |
| **Gateways** | Hold SSE connections from apps; each keeps every connected device's context; consume Kafka as a broadcast; re-evaluate their own devices on a change and push only changed answers | A gateway's own connections are its natural shard, so no separate evaluator tier, context store or hash ring is needed (§6, decision 5). |
| **User Attribute Service** + cache | Resolves server-only attributes and segment membership for a user (KYC tier, risk segment) | Keeps sensitive targeting data off the phone (C5). |
| **Scheduler + Guardrail monitor** | Executes scheduled ramps; watches payment success rate per variant and triggers kill/rollback through the Flag Service | Safe rollouts with no new write path (C11). |
| **Exposure pipeline** | SDKs and gateways batch "user saw variant" events to Kafka asynchronously | Analytics without touching the hot path (C12). |

### 5.3 Evaluation (shared by SDK and gateway)

**One evaluation library, used by both read paths, so the app and the backend compute identical answers for the same `config_version`** (C3).

1. **Flag killed → `off`** (or the kill variant). Nothing else is evaluated.
2. Prerequisite flags evaluated first; if any is not satisfied → default (C8).
3. Targeting rules in order; **first match wins**. Rules may reference server-side attributes and segments (C5).
4. Percentage / weighted variants by hash bucket:

```latex
\text{bucket} = \text{hash}(\text{flag\_key} + \text{salt} + \text{bucket\_key}) \bmod 10000
```

`bucket_key` is `user_id` or `device_id`, chosen per flag (C6). A user is in a 30% rollout when bucket < 3000.

### 5.4 Path 1 — backend services (no added latency)

1. On startup the SDK downloads the snapshot (from the Config API / edge cache) and keeps the last one on local disk.
2. It opens a stream for rule changes and applies each event if its version is newer.
3. Each change builds a new immutable rules map and **swaps a single pointer; readers never lock**.
4. `isOn(flag, ctx)` runs in memory in microseconds. The request context already carries the user's server-side attributes, added once at the API edge (C5).
5. If the stream breaks, the SDK keeps serving the last snapshot and reconnects with backoff; heartbeats with `config_version` reveal any gap, which triggers a fresh snapshot fetch.

### 5.5 Path 2 — the PhonePe app (instant changes)

1. App opens → SSE to a gateway through the load balancer, with its token and last `config_version`.
2. Gateway resolves server-side attributes for the user (attribute cache), stores the device context alongside the socket, evaluates every client-visible flag, and sends the values.
3. When a change arrives from Kafka, **every gateway re-evaluates only its own connected devices for that flag and pushes only values that changed**. A kill switch has one answer for everyone, so the same bytes go to every socket.
4. The app applies new values at safe points (C2), persists them locally, and uses them next launch if offline.
5. Apps in the background have no socket; on foreground they fetch with `If-None-Match` and reconnect.

### 5.6 Two request paths from the app

**The flag stream and the app's normal API calls are separate paths. User actions like paying never travel over the SSE connection.**

- **Path A — normal API calls** (pay, balance): `App → DNS / WAF → Load balancer → API gateway ("API edge") → backend service pods`. The API gateway verifies the token, rate-limits, routes, and attaches the user's server-side attributes to the request context so backend SDKs evaluate flags locally.
- **Path B — flag stream**: `App → Load balancer → Flag gateways (SSE)`. One long-lived connection, opened once, carrying only flag updates from server to app.

Why separate: Path A is millions of short requests, Path B is millions of idle long-lived connections — different tuning and autoscaling, and API gateways often have idle timeouts that would cut SSE. It also isolates failure: **if flag gateways struggle, payments still flow and apps use cached values**. Both can sit behind one domain and load balancer, routed by path (`/v1/flags/stream` → flag gateways).

### 5.7 Config API and the service SDK in detail

**Config API** is an ordinary internal, stateless service with a few replicas behind an internal load balancer. It hands services their copy of the rulebook and keeps it current — like a newspaper subscription: **the full bundle once, then daily updates**.

- **How it gets the flags** — on startup it reads all flags from PostgreSQL (a read replica is enough) and builds the ruleset in memory tagged with the current `config_version`; then it consumes Kafka and applies each change. A restart repeats this; PostgreSQL is the source of truth.
- **Edge cache** — an HTTP cache (CDN or internal Nginx/Varnish) in front of it. Snapshot 9041 never changes, so it is cached by version and absorbs mass pod restarts. **This works only for the rules snapshot, which is identical for every pod — never for apps' per-user answers.**
- **Why pods do not read the DB or Kafka directly** — thousands of pods would hammer the DB; **Kafka holds changes, not current state**, so a new pod would have to replay history; and a few Config API instances keep Kafka's client count small.
- **Today it does not filter by caller** — every service gets the whole ruleset. If flags grew to hundreds of thousands, it would identify the calling service (mTLS cert or service token), serve only the namespaces that service declares (e.g. `payments.*`, `platform.*`), and cache per (namespace set, version). The cost: an undeclared namespace makes a check silently fall back to its default.

**The SDK** is a client library each backend service includes, like a Redis client. Every pod runs it in-process.

1. At startup it calls `GET /config/snapshot`, parses the JSON once into an in-memory hash map `flag_key → parsed flag`, and keeps a backup file on local disk. JSON is only the wire and backup format; checks never re-parse it.
2. It keeps one long-lived stream (SSE or gRPC) to a Config API instance. A few thousand pods means a few thousand connections over a few replicas.
3. On each change it builds a new map and swaps one pointer.

**Why pods get rules, not answers** — a phone serves one user, so one answer per flag suffices. **A pod serves thousands of users a second**: at a 30% rollout, Ravi (bucket 1200) gets "on" and Priya (bucket 7800) gets "off" in the same second on the same pod. No single final value exists, so the pod evaluates per request. Asking the Config API per check would be the central evaluation service decision 1 rejects.

**Scenario.** At 7 PM on a sale day payments-service scales from 200 to 260 pods. Each new pod downloads snapshot 9041 (mostly from the edge cache), loads it, and opens `stream?since=9041`. At 7:05 an admin ramps `new_checkout` to 50%; the change reaches the Config API via Kafka and is pushed to all 260 pods, which swap to 9042. A pod whose stream blipped for 10 s reconnects with `since=9041` and receives just the missed change. A pod restarting while the Config API is down loads its disk copy and keeps working.

### 5.8 Gateways in detail

- **What it is** — an internal service we build on an event-loop server (Netty, Go or Node) behind a layer-4 load balancer. **Not a managed API gateway**: those are built for short request/response calls and handle millions of long-lived connections poorly.
- **Where state lives** — in the gateway process's memory: `device_id → {open socket, context, last values sent}`. The SSE connection is that open socket, which is why the gateway is stateful.
- **How it gets the context** — the app sends `device_id`, app version and platform on connect; `user_id` comes from the auth token; server-side attributes come from the attribute service.
- **How many** — one well-tuned node holds roughly a few hundred thousand idle connections, so tens of millions of devices need tens to a few hundred nodes.
- **How it re-evaluates** — every gateway holds the full ruleset and runs the same evaluation library as the SDK. On a change to flag F it evaluates F for each of its own devices, compares with the last value sent, and pushes only if different. **It does not pick a subset in advance; evaluation is cheap, so it checks everyone and sends only to those whose answer changed**: a 30% → 50% ramp messages buckets 3000–4999 (about 20%); a kill messages only devices currently "on"; a `city = Bengaluru` rule messages only matching devices.
- **"Natural shard"** — sharding means each machine handles only its part. **The load balancer already sends each phone to one gateway**, so with 40M devices on 100 gateways each re-evaluates only its own ~400K, in parallel, with no hash ring or coordinator.

### 5.9 Attribute service and what clients can fake

**Attribute service** stores per-user, server-side data used for targeting: KYC tier, account age, risk segment, consumer vs merchant, employee flag, and segment memberships ("beta testers", "high-value users"). It is filled by other systems (user profile, risk, data pipelines) and serves fast lookups from a key-value store such as Redis. Its readers are the gateways (once per connection) and the API gateway (once per request). Example rule it enables: "UPI Lite for KYC-full users in Karnataka, 20%". Without rules on server-side data, it can be dropped.

**What a client can and cannot fake:**

| Kind | Examples | Comes from | Fakeable? |
| --- | --- | --- | --- |
| Server-derived | user_id, KYC tier, segments, risk, account age | user_id from the signed token; the rest from the attribute service | **No — never read from the request** |
| Client-reported | app version, platform, OS, device model, language | The app on connect | Yes |

1. **Server-derived values are never taken from the request**; a tampered `kyc_tier: full` is ignored. Since `user_id` comes only from the token, a user cannot pick their hash bucket.
2. Client-reported values are used only where lying gains nothing — faking a newer app version just enables a feature the old app cannot run.
3. Phones hold only their own answers, never rules or user lists. A rooted phone can flip its cached `upi_lite: off` to `on`, but that only changes the UI; the backend evaluates with its own context and rejects. **The phone decides UI; the server decides what happens.**

## 6. Design decisions and trade-offs

**Every decision below trades a little freshness or memory for zero latency and no single point of failure on the payment path.** The table is the summary; each subsection gives the defence to use when the interviewer pushes back.

| # | Decision | Rejected alternatives | What we pay for it |
| --- | --- | --- | --- |
| 1 | **Evaluate flags in-process in services** | Central evaluation API; Redis lookup per check | Every pod holds a few MB of rules; changes are eventually consistent |
| 2 | **Ship the entire ruleset to every SDK and gateway** | Fetch flags on demand; per-service subsets | Bandwidth on bootstrap; unused flags in memory |
| 3 | **Apps receive answers, not rules** | Ship rules and evaluate on the phone | Gateways must re-evaluate devices on every change |
| 4 | **Push over SSE** | Polling, long polling, WebSocket, FCM/APNs | Must hold tens of millions of idle connections |
| 5 | **One gateway tier that holds sockets *and* evaluates** | Separate connection servers + evaluators with a hash ring and context store | Every gateway reads every change and holds all rules |
| 6 | **Hash-based bucketing** | Random per request; stored per-user assignments | Changing the salt reshuffles everyone (so we never do it implicitly) |
| 7 | **PostgreSQL as source of truth** | NoSQL; etcd / ZooKeeper / Consul as the store | Single primary for writes |
| 8 | **Transactional outbox → Kafka** | Write DB then publish; Redis pub/sub; gateways polling the DB | Relay process + a little extra latency |
| 9 | **Kafka as a broadcast** (one consumer group per gateway/SDK host) | One shared consumer group | Every consumer reads every change |
| 10 | **Backend enforces critical flags** | Trust the push to reach every app | Each critical flow checks a flag on the server too |
| 11 | **Availability over consistency, bounded by `max_staleness`** | Fail closed whenever the flag system is unreachable | A client can be stale for seconds; critical flags fall back to safe values |
| 12 | **One global `config_version` beside per-flag versions** | Per-flag versions only | One more counter in the save transaction |

### 6.1 In-process evaluation (decision 1)

- **Why:** a payment request may check several flags across several services. Even 1 ms per remote check adds up along the call chain, and every check becomes a dependency that can time out. **In-process evaluation is pure CPU, microseconds, and keeps working when the flag system is down.**
- **Cost:** pods may run a few seconds behind after a change; SDKs need a careful update path (immutable map, atomic swap).
- **Pushback — "a central service is simpler and always consistent":** consistent, yes, but it puts the flag system on the critical path of every payment. **Seconds of staleness are acceptable; an outage of payments is not.** Critical flags are still enforced consistently enough via decision 10.

### 6.2 Ship the whole ruleset (decision 2)

- **Why:** a few thousand flags at about 1 KB each is a few MB — smaller than most service binaries' config. Shipping everything removes the question "which flags does this service need?" and makes every evaluation local.
- **Cost:** a little memory and bootstrap bandwidth per pod. Snapshots are compressed and cached by `config_version`, so bootstraps are mostly cache hits.
- **When it would change:** if flags grew to hundreds of thousands or rules embedded huge user lists, we would ship per-namespace subsets and move large segments to the attribute service (already done for segments, C5).

### 6.3 Answers to the app, not rules (decision 3)

- **Why:** rules contain targeting logic, employee allow-lists, risk segments and names of unreleased features. **In a payments app those must not be extractable from the APK.** Answers are also tiny, and evaluation logic can change without an app release.
- **Cost:** the server must re-evaluate every connected device when a flag changes.
- **Pushback — "evaluate on the phone and just broadcast the change":** cheaper fan-out, but it leaks rules, needs server-only attributes on the phone (which we refuse, C5), and old app versions would run old evaluation code forever. Re-evaluation is cheap anyway: each gateway does it for its own devices in memory.

### 6.4 Push over SSE (decision 4)

- **Why not polling:** to get a few seconds of freshness, tens of millions of apps would each call every few seconds — millions of requests per second that almost always return "nothing changed". Longer intervals make the kill switch slow.
- **Why not WebSocket:** **traffic is one-way (server → app).** SSE is plain HTTP, works through proxies and load balancers, and has reconnect and resume (`Last-Event-ID`) built in.
- **Why not FCM/APNs:** delivery is best-effort, can be delayed or throttled, and is outside our control. At most a nudge for backgrounded apps.
- **Cost:** holding many idle connections; handled by event-loop gateways and horizontal scaling.

### 6.5 One gateway tier (decision 5)

**This is the biggest simplification and the one most worth defending.**

- **The heavier alternative:** dumb connection servers holding sockets, plus evaluator servers that own slices of devices via consistent hashing (with etcd leases), plus a context store so a failed evaluator's slice can be rebuilt, plus routing of each answer back to the right connection server.
- **Why we do not need it:** that split exists for when rules plus device contexts are too big or too costly to keep on every box. **Here the ruleset is a few MB, so every gateway holds all of it.** The device context arrives with the connection and lives next to its socket. The load balancer already spreads devices evenly, so each gateway's own sockets are a natural shard: on a change, all gateways evaluate their slices in parallel with no coordination.
- **What we gain:** no hash ring, no leases, no context store, no cross-tier routing, and a trivial failure story — **a dead gateway's apps reconnect elsewhere and resend their context**.
- **Cost:** every gateway receives every change (fine at a handful of changes per minute) and does both I/O and evaluation. If evaluation CPU ever starves connection handling, split it out then.

**Why no hash ring or coordinator.** A ring is needed when a specific node must own a piece of state and others must find that node. **Here nobody ever asks "which gateway holds device X?"** — every change is broadcast to all gateways — and gateways hold nothing that must survive a crash (rules reload from the Config API and Kafka; context is resent by the app).

- **A gateway crashes:** its apps reconnect with backoff and jitter through the load balancer to other gateways, sending token, device info and last `config_version`; the new gateway fetches attributes, evaluates and sends a fresh snapshot, so changes missed in the gap are caught up. **Nothing is reassigned.** Keep 20–30% spare capacity so survivors absorb the reconnects.
- **Adding gateways at peak:** the new node loads the snapshot, starts reading changes, passes its health check, and the least-connections load balancer sends it new connections. Existing connections do not move on their own; short mobile sessions fill new nodes within minutes, or overloaded gateways ask a slice of their apps to reconnect after a random delay.
- **When you would need a ring:** if some service had to push to one specific device ("notify user X now"), you would need a device → gateway registry. Broadcasting every change avoids it.

### 6.6 Hash-based bucketing (decision 6)

- **Why:** **deterministic with no storage.** The same user gets the same answer on every node, after restarts, on app and backend alike. Ramp-up keeps the existing audience; ramp-down removes the newest.
- **Rejected — stored assignments:** millions of rows per flag, a lookup per evaluation, and a consistency problem between stores.
- **Cost:** the split is statistically, not exactly, X%. Fine for rollouts; experiment analysis uses exposure logs (C12).

### 6.7 PostgreSQL as source of truth (decision 7)

- **Why:** rare writes, tiny data, and **we need transactions — the flag, its history row, the global version and the outbox row must commit together.** Constraints and compare-and-set updates are natural.
- **Rejected — etcd / ZooKeeper / Consul as the store:** good at watches, but would put tens of millions of watchers in front of them (impossible) or need the same fan-out tier anyway; weaker for history, audit queries and approvals.
- **Cost:** a single write primary. Writes are rare, and reads never touch it on the hot path.

### 6.8 Transactional outbox → Kafka (decision 8)

- **Why:** "write DB, then publish" is a dual write; **a crash in between leaves the DB saying "killed" while nothing downstream hears it — the worst possible failure for a kill switch.** The outbox makes publish part of the same commit; the relay retries until it succeeds.
- **Rejected — Redis pub/sub:** fire-and-forget; a subscriber that is reconnecting misses the message forever. **Rejected — gateways polling the DB:** thousands of pollers on the primary and polling latency.
- **Cost:** one relay process and up to the relay's poll interval (or CDC lag) of extra latency; at-least-once delivery, handled by version-based dedupe.

### 6.9 Kafka as a broadcast (decision 9)

- **Why:** **every gateway needs every change because every gateway may hold devices affected by any flag.** A shared consumer group would hand each message to only one gateway.
- **Cost:** N consumers each read the whole topic — trivial at this write rate. Order is preserved with a single partition (or partition by flag key).
- For thousands of service pods, SDKs do not connect to Kafka directly; they stream from the Config API, which is itself a broadcast consumer. This keeps Kafka's client count small.

### 6.10 Backend enforcement of critical flags (decision 10)

- **Why:** **a push can never reach a phone that is offline, backgrounded or on a flaky network.** For a payment kill switch, "most apps got it" is not enough. The service owning the flow checks the same flag in-process and rejects with a clean error plus the latest flag values.
- **Cost:** critical flows check the flag in two places, and app and backend can briefly disagree (handled by C3: backend wins).

### 6.11 Availability over consistency (decision 11)

- **Why:** if the flag system is down, failing closed (treat everything as off) would switch off features en masse — itself an outage. **Clients keep serving last-known values.**
- **Bound:** flags marked critical carry `max_staleness`. Past it, the client falls back to the flag's declared safe value. **So staleness is bounded where it matters, unbounded where it does not.**

### 6.12 A global config version (decision 12)

- **Why:** **one number names the whole ruleset.** Snapshots are cached by it, clients resume from it, heartbeats expose gaps with it, and multi-flag changes become atomic because they share it.
- **Cost:** a single-row counter updated in every save — trivial at this write rate.

## 7. Deep dives

The base design handles the happy path; these sections answer each added complexity. **Lead with D1–D3 (they are the core of the original question)**, then take C1–C12 as the interviewer raises them.

### D1. Never losing a change (outbox + Kafka)

- **The save transaction writes `flags`, `flag_versions`, bumps `config_sequence`, and inserts an `outbox` row — all or nothing.**
- The relay publishes outbox rows to Kafka and marks them sent; **a crash causes a re-publish, never a loss**. Delivery is at-least-once; consumers drop any event whose version is not newer than what they hold.
- Kafka keeps days of history, so a gateway or SDK that was down replays from its offset or simply refetches the snapshot.
- Gap detection: SSE heartbeats carry the latest `config_version`. Service SDKs receive every change, so a heartbeat ahead of their version means they missed an event and must refetch. Apps receive only changes that affect them, so for apps the heartbeat simply confirms their answers are current as of that version; they catch up on reconnect. This closes the hole left by any dropped push.

**The outbox and the relay.** **The outbox is an ordinary PostgreSQL table in the same database as `flags`; the relay is a separate small process that moves its rows to Kafka.**

| Relay | How it works | Trade-off |
| --- | --- | --- |
| Polling | Queries `outbox WHERE published = false` every few hundred ms, publishes, marks sent | Simple; adds a little latency and DB load |
| Change data capture (Debezium) | Reads committed outbox rows from PostgreSQL's write-ahead log | Milliseconds, no polling load; one more component to run |

**Debezium does not poll the WAL.** It uses **logical replication**, the same mechanism read replicas use: it creates a replication slot that records how far it has read, opens one long-lived replication connection, and PostgreSQL's WAL sender decodes each committed transaction (via the built-in `pgoutput` plugin) and pushes it down that connection immediately. Debezium acknowledges each position after publishing to Kafka. Only committed transactions are delivered, in commit order, and a restart resumes from the slot; Debezium's outbox event router turns rows into clean Kafka messages.

The cost to name in an interview: a slot makes PostgreSQL **keep WAL until it is acknowledged**. If Debezium is down for hours, WAL piles up and can fill the database disk — so **monitor slot lag, alert on it, and cap retained WAL with `max_slot_wal_keep_size`**. Published outbox rows are cleaned up by a periodic job.

### D2. Zero-latency evaluation in services

- The rules live in an **immutable** map; a change builds a new map and swaps one atomic reference. **No locks on the read path, no torn reads mid-update.**
- Evaluation is pure CPU: a few hash and comparison operations per check.
- Startup never blocks on the network for long: load the last snapshot from local disk, serve from it, then refresh. If nothing exists at all, code defaults apply.
- Why not a Redis lookup per check: even 1 ms per flag, several flags per request, across a payment call chain adds real latency and **makes the flag system a hard dependency of payments**.

### D3. Instant fan-out to millions of apps

- Gateways are event-loop servers holding hundreds of thousands of idle SSE sockets each; add nodes to add capacity.
- **Every gateway is its own Kafka consumer (broadcast). On a change, each re-evaluates only its local devices, in parallel with all other gateways.** Total time ≈ time for one gateway to scan its own devices.
- **Push only diffs**: a 30% → 50% ramp messages only the ~20% whose answer changed.
- Backpressure: slow sockets get their events coalesced (latest value per flag wins), never queued forever.

**Heartbeats.** **A heartbeat is not a new request and not triggered by Kafka: it is a small message the gateway writes on a timer (every 30–60 s) into the already-open SSE response**, alongside flag-change events.

```
event: flags
data: {"config_version": 9042, "flags": {"new_checkout": "on"}}

event: heartbeat
data: {"config_version": 9044}
```

It **keeps the connection alive** through load balancers and mobile networks that drop idle TCP; lets the app **detect a dead connection** (nothing for two intervals → reconnect); and **confirms the app is current**. The trade-off is the interval: shorter detects dead connections faster but costs battery (each one wakes the radio) and fleet load (tens of millions of connections at 30 s is on the order of a million tiny writes per second). Set it just under the load balancer's idle timeout, foreground only.

### D4. Kill switch, end to end

*Kill switch · path, timing and backstop*

```mermaid
flowchart TB
    A["On-call hits kill<br/>One click, no approval"] -- "tens of ms" --> B["Save transaction<br/>Flag + outbox, one commit"]
    B -- "milliseconds" --> C["Outbox to Kafka<br/>Debezium, mirrored to every DC"]
    C --> D["Config API to pods<br/>SDKs swap the rules map"]
    C --> E["Gateways<br/>Same 'off' to every app that had 'on'"]
    D -- "about 1 s total" --> F["Services enforce off<br/>Killed calls rejected"]
    E -- "1–2 s total" --> G["Open apps switch<br/>At the next flow start"]
    F -.-> H["Backstop for missed pushes<br/>Backend rejects stale apps and returns new flags<br/>reconnects resume by version"]
    G -.-> H
```

| Hop | Typical time | What keeps it fast |
| --- | --- | --- |
| Save transaction | Tens of ms | One small row update + outbox row; on-call needs no approval |
| Outbox → Kafka | Milliseconds | Debezium is pushed the commit from the WAL |
| Kafka → Config API and gateways | Milliseconds | Every consumer reads in parallel (broadcast) |
| Config API → pods | Milliseconds | Open stream; SDK swaps one pointer |
| Gateways → apps | Hundreds of ms to ~1 s | Same answer for everyone, no per-device evaluation; hundreds of gateways push in parallel to their own sockets |

These are typical figures for this kind of setup, not measurements. What makes the kill land, not just travel fast:

1. **Cannot be lost** — kill and outbox commit together; Kafka keeps it across consumer restarts; reconnects resume from `config_version`.
2. **Dead connections are noticed** — heartbeats trigger reconnect and catch-up.
3. **Missed pushes are still stopped** — the backend enforces the kill; a stale app's request is rejected with the new flag values.
4. **Long-isolated clients fail safe** — `max_staleness` on critical flags falls back to off.
5. **Payments in progress do not break** — `kill_mode` decides (C2).
6. **Visible** — pods and gateways report `config_version`; alert if any part of the fleet lags. Optionally, gateways process kill events ahead of routine changes.

### D5. Different values for different services or teams

**A flag is rules, not one global true/false.** Every pod receives the same rules and `config_version`, but evaluates them with its own context, so a team testing a flag does not turn it on for everyone.

| Situation | Use |
| --- | --- |
| Try a feature before production | **Environments** — dev, staging and prod each have their own flags and `config_version`; the SDK starts with `env=staging` |
| Internal change in one service first (e.g. a new DB client) | **Target by service** — the SDK adds the caller's service name (from pod identity) to the context; rule `service in [checkout-service]` |
| User-facing feature across the app and several services | **Target by user** — QA/employee IDs, then a percentage |
| Two teams controlling different behaviour | **Separate flags** in their own namespaces |

**Caution on service targeting** — this is about the rule, not sync. With `new_pricing: on for checkout-service, else off`, both services hold the same rule at the same version, yet for one user checkout prices with the new engine (₹95) while payments validates with the old (₹100), and the payment fails. **If one user's flow crosses several services, target by user so every service gives that user the same answer.**

### D6. Access control (RBAC)

Role-based access control: **permissions attach to roles, and people get roles.** It lives in the Flag Service.

| Role | Can do |
| --- | --- |
| Viewer | See flags and history |
| Editor (per team) | Create and edit flags in their own namespace, e.g. `payments.*` |
| Approver | Approve changes to `payments-critical` flags |
| On-call | **Kill any flag — nothing else, no approval** |
| Admin | Manage roles and namespaces |

A rewards-team editor cannot touch `payments.new_checkout`; a payments editor can, but a `payments-critical` change waits for an approver; at 2 AM on-call can kill it in one click. **Every action lands in `flag_versions` with who and why.**

### C1. Ramp up and ramp down

- Bucket = hash(flag_key + salt + bucket_key) mod 10,000. In the rollout if bucket < percentage × 100.
- 30% → 50%: buckets 0–2999 stay in; 3000–4999 join. **Existing audience keeps the feature; new audience is added.** Because gateways re-evaluate connected devices, users already in the app get it within seconds — that is what "applies to the existing audience" means.
- 50% → 30%: **exactly buckets 3000–4999 leave — the users added last**, which is what you want when backing off.
- **The salt is fixed at flag creation.** Changing it reshuffles everyone, so it is a separate, explicit "reshuffle" action, never a side effect.
- **Never cache per-user answers server-side**; always evaluate from rules, so a ramp can never be hidden by a stale cache.

**Why a salt at all.** Changing the salt reshuffles everyone, which is why it is set once at creation (defaulting to the flag key) and never changes in normal edits; with the same salt, ramps only add or remove users at the edge. For plain rollouts `flag_key + bucket_key` would work. A separate salt adds three controls:

1. **Deliberate reshuffle** — after a bad experiment, the exposed 30% already had a poor experience; a new salt gives a fresh, unbiased 30%.
2. **Rename without reshuffling** — rename the flag key, keep the salt, nobody moves.
3. **Same users across flags** — give a UI flag and its backend flag the same salt so the same 30% get both.

### C2. Payments in progress when a kill lands

Think of a restaurant pulling a dish: it can stop taking new orders but finish plates already cooking (**`block_new`**), or stop everything now and ask those customers to reorder (**`abort_inflight`**). **On-call picks one when killing.**

Ravi pays ₹500 on the new checkout: (1) **start** — the variant "new checkout" is saved on the payment record and the app pins it for the flow; (2) **pay** — PIN entered, money debited; (3) **confirm** — success. The kill lands between steps 1 and 2.

|  | `block_new` (stop new, finish current) | `abort_inflight` (stop everything now) |
| --- | --- | --- |
| Ravi's payment | Continues on its recorded variant and completes | Backend refuses step 2; nothing debited; Ravi sees "please try again" and retries on the old checkout |
| New payments | Old checkout | Old checkout |
| Use when | The feature is annoying but not harmful (confusing screen, slow) | The feature itself causes harm (double charges, wrong amounts) |

**Never switch mid-way.** If step 1 priced with the new logic and step 2 with the old, the amounts could disagree and the payment fail or charge wrongly. **A payment stays on its starting version or is stopped cleanly and restarted.** The app likewise applies new flag values at the next flow start, not mid-screen.

**The propagation race.** **`abort_inflight` works only if the pod handling step 2 already has the kill.** If Ravi's PIN arrives in the second before the kill reaches that pod, the payment goes through. (`block_new` is barely affected — propagation only decides when new payments stop.) Closing the window, in increasing strength:

1. **Fast propagation** — pods usually receive the kill within about a second.
2. **Check right before money moves** — the debit step checks the flag at the last moment, not earlier in the request.
3. **Strongly consistent check for money-moving flags** — for the handful of flags that guard debits, the debit step reads the kill state from the database (or a fast store kept in sync with it) instead of memory: a few ms per payment, no window. Everything else stays in-memory.
4. **Reconciliation** — payments made on the killed flow during the window are found by the variant recorded on each payment and refunded or corrected.

### C3. App and backend disagree

- Both use the same evaluation library and the same `config_version`, so they agree as soon as both have the change; the gap is seconds.
- **The backend is authoritative** for anything with side effects. The app's value only decides which UI to show.
- The app sends the `config_version` and variant it used in a header. If the backend is newer and disagrees, it rejects with a "flags stale" response and the new values; the app refreshes and re-renders. If the backend is older (lagging by a second), it serves its own decision; that window is short and bounded by D1's gap detection.

### C4. Stale or offline apps and the kill switch

- Push cannot reach a backgrounded or offline phone, so **every critical flag is also enforced in the backend** by the in-process SDK. A stale app that calls a killed API gets a clean "feature unavailable" response plus the latest flag values.
- Every backend response carries `X-Flags-Version`; a newer value triggers an app refresh even without SSE.
- **Critical flags carry `max_staleness`.** If the app has not heard from the flag system for longer than that, it falls back to the flag's safe value (usually off) rather than trusting an old "on".
- On every foreground, the app does a cheap conditional fetch (`If-None-Match`).

### C5. Targeting on server-only attributes

- **The phone never sends or receives KYC tier, risk segment, or merchant category.**
- **Gateways** fetch these from the User Attribute Service (behind a cache) once per connection and store them with the device context.
- **Backend services** get them from the request context: the API edge resolves them once per request (from the auth token claims or one cached lookup) and passes them downstream, so the SDK never makes a call.
- Large segments (millions of user IDs) are not shipped to every SDK. The attribute service answers "which segments is this user in?", and rules test segment IDs.
- Trade-off: attributes in the context can be minutes old. For most targeting that is acceptable; flags needing fresh data must be evaluated where the data lives.

### C6. Logged-out → logged-in

- **Each flag declares `bucket_by`.** Flags that span login (onboarding, login screen) bucket by `device_id`; flags after login bucket by `user_id`, so the user is consistent across devices.
- If one experiment must span both, record the device's assignment at first exposure and alias it to the user ID on login, so the user keeps their variant.

### C7. Changing multivariate weights

- **Variants own contiguous bucket ranges**: A = 0–3399, B = 3400–6699, C = 6700–9999.
- Changing weights moves range boundaries, so only users in the bucket ranges that change owner switch variants. Move boundaries in the order that reassigns the fewest buckets, and tell experiment owners that changing weights mid-experiment contaminates results.

### C8. Prerequisite flags

- Prerequisites form a graph; **the Flag Service rejects any save that creates a cycle** (depth-first search over the graph at save time) and caps the depth.
- Evaluation computes prerequisites first; results are memoised within one evaluation.
- Related flags can be changed in one transaction, which gives them one `config_version`, so **no client ever sees half of a coordinated change**.

### C9. Reconnect storm

- Clients reconnect with **exponential backoff and full jitter**; the server can send an SSE `retry` hint to spread them further.
- Gateways admit new connections through a rate limiter and answer 503 + `Retry-After` when over the limit, so they stay healthy instead of falling over.
- **Gateway deploys drain gradually**: the gateway tells its clients to reconnect after a random delay, then closes sockets over minutes, never all at once.
- Bootstrap fetches are keyed by `config_version` and answered by the gateway with a cheap "nothing changed" when the app is already current (per-user answers cannot be CDN-cached; only the service rules snapshot, identical for every pod, is served from an edge cache).

### C10. Multiple data centres

- Writes go to one primary DB (rare, so cross-DC write latency is fine); **the `flag-changes` topic is mirrored to Kafka in every DC.**
- Gateways and SDKs in each DC consume their local Kafka, so propagation does not cross the WAN per device.
- A DC cut off from the primary keeps serving its last-known config (availability), but `max_staleness` on critical flags makes them fall back to safe values if the partition lasts too long.
- **If the primary DC is lost, writes pause until DB failover; reads and evaluation keep working everywhere.**

### C11. Safe rollouts

- Scheduled ramps are executed by the Scheduler as ordinary versioned saves through the Flag Service — same outbox path, same audit.
- **The Guardrail monitor compares payment success rate and latency between variants; on a breach it calls the kill API as a system user and pages the owner.**
- Flags tagged `payments-critical` require a second approver for any change **except a kill (killing must stay one click)**.

### C12. Exposure logging

- SDKs and gateways record (user, flag, variant, config_version) into an in-memory buffer, deduplicated per user per flag per session, and flush batches to Kafka asynchronously.
- **If the buffer is full, events are dropped and counted, never blocking evaluation.**
- Downstream, events land in the analytics store for experiment analysis and for answering "why did this user see the new checkout?".

## 8. Sequence diagrams

Five sequences cover what an interviewer usually asks you to walk through: connect, save, fan-out, a stale client, and a change in the middle of a payment. Solid arrows are requests or events; dashed arrows are responses.

### 8.1 App connects and bootstraps

*Sequence · app connect and bootstrap*

```mermaid
sequenceDiagram
    participant App as PhonePe app
    participant LB as Load balancer
    participant GW as Gateway
    participant Attr as Attribute Svc
    App->>LB: 1 · open SSE stream
    LB->>GW: 2 · forward
    GW->>Attr: 3 · get user attributes
    Attr-->>GW: 4 · KYC tier, segments
    GW->>GW: 5 · keep context with socket, evaluate flags
    GW-->>App: 6 · snapshot + config_version
    GW->>App: 7 · heartbeat (latest version)
    App->>App: 8 · on reconnect, send last version
```

The gateway resolves server-only attributes once per connection and keeps them beside the socket, so later re-evaluations need no lookups. Heartbeats carry the latest `config_version`; a reconnecting app sends its version and the gateway refreshes it if it is behind (D1).

### 8.2 Saving a change (30% → 50%)

*Sequence · saving a change (write path)*

```mermaid
sequenceDiagram
    participant Admin
    participant FS as Flag Service
    participant DB as PostgreSQL
    participant Relay as Outbox relay
    participant Kafka
    Admin->>FS: 1 · PUT flag 30% → 50%
    FS->>DB: 2 · BEGIN, CAS update
    FS->>DB: 3 · + history, outbox
    FS->>DB: 4 · COMMIT
    DB-->>FS: 5 · committed
    FS-->>Admin: 6 · saved as v13
    Relay->>DB: 7 · fetch unsent rows
    Relay->>Kafka: 8 · publish change
    Relay->>DB: 9 · mark rows sent
```

**The change, its history row and its outbox row commit together (steps 2–4).** If the relay crashes after step 8 but before step 9, the change is published again; consumers drop the duplicate by version.

### 8.3 The change fans out

*Sequence · a change fanning out (read paths)*

```mermaid
sequenceDiagram
    participant App as PhonePe app
    participant GW as Gateway
    participant Kafka
    participant Cfg as Config API
    participant SDK as Service SDK
    Kafka->>GW: 1 · change event
    Kafka->>Cfg: 2 · change event
    GW->>GW: 3 · re-evaluate own devices
    GW->>App: 4 · push changed values
    Cfg->>SDK: 5 · rule-change event
    SDK->>SDK: 6 · build new map, atomic swap
    App->>App: 7 · apply at next flow start
```

Gateways and the Config API each consume Kafka independently (broadcast). **Each gateway re-evaluates only its own devices; for a 30% → 50% ramp, only devices in buckets 3000–4999 get a message.** Service SDKs swap their rules map without locks.

### 8.4 Stale app hits a killed API

*Sequence · stale app hits a killed API*

```mermaid
sequenceDiagram
    participant App as Stale app
    participant Edge as API edge
    participant Pay as Payment service
    App->>Edge: 1 · POST /pay (flags v9041)
    Edge->>Pay: 2 · request + user attributes
    Pay->>Pay: 3 · SDK says new_checkout is killed (v9042)
    Pay-->>App: 4 · 409 + latest flags
    App->>App: 5 · apply flags, show classic checkout
    App->>Edge: 6 · POST /pay (classic)
    Edge->>Pay: 7 · forward
    Pay-->>App: 8 · 200 OK
```

The app missed the push (it was in the background). **The payment service enforces the flag in-process, rejects with the latest flags, and the app retries on the classic flow** (C3, C4).

### 8.5 Payment that spans a kill

*Sequence · payment spanning a kill*

```mermaid
sequenceDiagram
    participant App as PhonePe app
    participant Pay as Payment service
    participant Stream as Flag stream
    App->>App: 1 · start checkout, pin variant = new
    App->>Pay: 2 · initiate (variant new)
    Pay->>Pay: 3 · record variant on transaction T
    Stream->>Pay: 4 · kill (mode block_new)
    App->>Pay: 5 · confirm T
    Pay->>Pay: 6 · T keeps its recorded variant and completes
    Pay-->>App: 7 · success
    App->>App: 8 · next checkout uses classic flow
```

**With `block_new`, a transaction keeps the variant recorded at initiation, so it never switches flows midway; only new checkouts lose the feature.** With `abort_inflight`, step 6 would instead reject T with a retryable error (C2).

## 9. How to present it in the interview

**Spend the first ten minutes making the interviewer agree on three numbers — few thousand flags, tens of millions of open apps, seconds to propagate — because they justify every later choice.**

### 9.1 A 60-minute plan

1. **0–8 min — Clarify.** Who reads flags (apps and services), how many flags, what "instantly" means, percentage semantics on ramp up/down, kill switch on payment paths.
2. **8–12 min — Estimates.** Ruleset is a few MB → ship it everywhere; writes are rare; the load is fan-out.
3. **12–20 min — APIs and data model.** Versioned saves, `config_version`, outbox table.
4. **20–35 min — HLD.** Draw the diagram in §5.1: one write path, two read paths (SDK and gateways). Explain hash bucketing and why services evaluate in-process.
5. **35–50 min — Deep dives.** D1 outbox, D3 fan-out, then C1 ramps, C4 kill switch on stale apps, C2 mid-transaction — in that order unless the interviewer steers.
6. **50–60 min — Failures and stretch.** Reconnect storm, DC loss, guardrails, exposure logging.

### 9.2 Mistakes that sink this question

- **A network call per flag check** (Redis or a flag service on the request path). It breaks "no added latency" and couples payments to the flag system.
- **Polling every N minutes** for the app. Either the kill switch is slow or polling load is enormous.
- **Random or stored per-user assignment.** Users flicker between variants, and ramps do not keep the existing audience.
- **Trusting the push for the kill switch.** Offline and backgrounded apps never get it; the backend must enforce critical flags.
- **Dual write** to DB and message bus. A crash between the two loses the change that mattered most.
- **Over-building** — consistent hashing, a context store and an evaluator tier for a few thousand flags. They pay off only when the ruleset is too large to hold on every node; at a few thousand flags they add failure modes without solving a problem.

### 9.3 One-line answers to likely follow-ups

| Interviewer asks | Short answer |
| --- | --- |
| Why SSE and not WebSocket? | Traffic is server → client only; SSE is plain HTTP with built-in reconnect and resume by event ID. |
| Why not FCM / APNs push? | Delivery is best-effort and throttled; use it at most as a nudge for backgrounded apps, never as the guarantee. |
| What if Kafka is down? | Changes wait in the outbox; clients keep last-known config; nothing is lost. |
| What if the Flag Service DB is down? | No new changes can be saved; every read path keeps evaluating from memory. |
| How do you know a change reached everyone? | Gateways and SDKs report their `config_version`; a dashboard shows the share of the fleet on each version. |
