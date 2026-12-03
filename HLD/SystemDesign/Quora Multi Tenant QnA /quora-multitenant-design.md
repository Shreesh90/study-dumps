# Design: Multi-Tenant Quora-like Q&A Platform

> Prompt: A Q&A platform that **starts as an internal company tool** and must later be **offered to other companies (multi-tenant SaaS)**.
> What decides the outcome: **defending every choice with trade-offs**, not just drawing boxes.

---

## 1. Functional Requirements

1. **Tenants & users** sign in through their company's **SSO**; every company's data is **isolated**.
2. **Post** questions, answers, comments.
3. **View** a question page (question + answers sorted by votes).
4. **Vote** (up/down) on questions and answers; **accept** an answer.
5. **Follow** topics, users, questions.
6. **Home feed** (personalized).
7. **Search** + **typeahead**.
8. **Notifications** (answer on my question, new content I follow).

## 2. Non-Functional Requirements

- **Read-heavy** (~100:1 reads:writes) → caching matters most.
- **Low latency**: p99 < 200 ms for feed / question page.
- **Tenant isolation is a hard requirement** (a cross-tenant leak ends the business).
- **Availability > consistency** for counts, feed, search (**eventual consistency OK**, seconds).
- **Strong consistency** for posting content, votes record, auth.
- **Noisy-neighbour protection** (one big tenant must not hurt others).
- Scales from **1 tenant → ~1,000 tenants**.

> Key opening line: **put `tenant_id` in every table, key, cache, index and event from day one** — even with one tenant. Retrofitting tenancy = migrating everything; adding it now = one column.

## 3. Capacity Estimation (SaaS scale)

Assume ~1,000 tenants, **10M users, 2M DAU**.

| Item | Estimate | Implication |
|---|---|---|
| Page views | 2M × 50 = 100M/day ≈ **1.2K QPS avg, ~5K peak** | Cache the read path |
| Questions | 200K/day ≈ 2/s | Trivial |
| Answers | 1M/day ≈ 12/s | Trivial |
| Votes | 10M/day ≈ 115/s, **~600/s peak**, concentrated on hot answers | **Hot-row** problem |
| Storage | 1M × 5 KB ≈ 5 GB/day ≈ **~2 TB/yr** | Outgrows one node → **shard** |
| Feed fan-out | 1M answers × ~200 followers = **200M writes/day (~2.3K/s, 10K+/s peak)** | Needs a write-scalable store |

> Takeaway: **write volume does NOT justify moving core data off an RDBMS**. Real problems: **reads, fan-out, search quality, hot rows**.

## 4. Entities

| Entity | Key fields |
|---|---|
| **Tenant** | tenant_id, name, domain, plan/tier, sso_config, shard/cell |
| **User** | tenant_id, user_id, email, name, role |
| **Question** | tenant_id, question_id, author_id, title, body, topic_ids, answer_count, **vote_count**, created_at |
| **Answer** | tenant_id, answer_id, question_id, author_id, body, **vote_count**, is_accepted, created_at |
| **Vote** | tenant_id, target_type (question/answer), target_id, user_id, value (+1/−1/0), updated_at |
| **Follow** | tenant_id, follower_id, followee_type (topic/user/question), followee_id |
| **Topic** | tenant_id, topic_id, name |
| **FeedItem** (derived) | tenant_id, user_id, created_at, item_type, question_id, answer_id, reason, actor_id |
| **Notification** (derived) | tenant_id, user_id, created_at, type, ref_id, read |

## 5. API Design

All requests are authenticated with `Authorization: Bearer <JWT>`. The **tenant is resolved from the host** (`acme.qa.com`) and must match the token's `tid`. **Pagination is cursor-based.**

```
# Auth
GET  /auth/login                         → redirect to tenant IdP (OIDC/SAML)
POST /auth/callback                      → issue access JWT + refresh token
POST /auth/refresh                       → new access JWT

# Questions / Answers
POST /questions                          {title, body, topic_ids}
GET  /questions/{qid}?cursor=            → question + top answers (by vote_count)
POST /questions/{qid}/answers            {body}
PUT  /answers/{aid}                      {body}
POST /questions/{qid}/accept/{aid}

# Votes (idempotent)
PUT  /votes                              {target_type, target_id, value: 1 | -1 | 0}

# Follow
POST   /follows                          {followee_type, followee_id}
DELETE /follows/{followee_type}/{followee_id}

# Feed / Search / Notifications
GET  /feed?cursor=
GET  /search?q=&cursor=
GET  /search/suggest?prefix=
GET  /notifications?cursor=
POST /notifications/read                 {ids}
```

- Votes use **PUT with an absolute value** (not "+1"), so **retries are safe (idempotent)**.
- Use cursors (`created_at`/`vote_count` + id), **never OFFSET**.

---

# Part A — Simple Design (meet each functional requirement)

Start: **one stateless app (monolith) + one PostgreSQL**. Add a component **only when a requirement forces it**.

### FR1 — Tenants & users sign in
- `tenants`, `users` tables; `UNIQUE(tenant_id, email)`.
- Tenant from host → redirect to **tenant's SSO** → app issues a **JWT** (`sub, tid, roles, exp`).
- **DB: PostgreSQL** — small, relational, needs **unique constraints + strong consistency**.
- Why not NoSQL: nothing is big or write-heavy; we would lose constraints and transactions for nothing.
- ⚠ Bottleneck: none. (A **JWT** avoids a session DB lookup on every request.)

### FR2 — Post questions & answers
- `questions`, `answers` tables, **PK (tenant_id, id)**, **FKs** answer→question, →user.
- **DB: stay on PostgreSQL** — relational data, **transactions** (insert answer + `answer_count++`; accept answer + reputation), ad-hoc admin queries.
- Why not **MongoDB**: embedding answers = unbounded documents (16 MB limit); referencing them = rebuilding joins badly.
- Why not **Cassandra**: built for huge write volume we don't have; loses joins, transactions, ad-hoc queries.
- ⚠ Bottleneck: a **single DB's storage/headroom** runs out as tenants grow; **FKs break once sharded**.

### FR3 — View question page
- Index `answers(tenant_id, question_id, vote_count DESC)` → index scan, no sort; cursor pagination.
- ⚠ Bottleneck: **100:1 reads** all hit the primary; **viral questions** hammer the same rows.

### FR4 — Vote
- `votes` PK `(tenant_id, target_type, target_id, user_id)` → **one vote per user per item**, upsert.
- Same transaction: `UPDATE answers SET vote_count = vote_count + 1`.
- ⚠ Bottleneck: **hot-row lock contention** — hundreds of votes/s on one popular answer row.

### FR5 — Follow
- `follows` edge table + reverse index (who follows X).
- Why not a **graph DB**: queries are **one hop** only; a graph DB isn't justified.
- ⚠ Bottleneck: none alone; high follower counts hurt FR6/FR8.

### FR6 — Home feed (pull on read)
- Join `follows` × recent `questions/answers` ORDER BY created_at LIMIT 20.
- ⚠ Bottleneck: the **most expensive query in the system**, run on **every app open**; hard to rank.

### FR7 — Search
- **Postgres full-text search** (`tsvector` + **GIN** index), filtered by tenant.
- Why not ES yet: one less system to run and keep in sync; good enough for one company.
- ⚠ Bottleneck: **weak relevance** (no boosting/fuzzy/vote-aware ranking), **no good typeahead**, competes with OLTP load.

### FR8 — Notifications
- Insert a `notifications` row for each follower **inside the answer request**; client **polls**.
- ⚠ Bottleneck: **write amplification** (5K followers = 5K inserts in-request), **synchronous coupling**, unbounded table, wasteful polling.

### Simple design
```
Client ─► LB ─► App (stateless monolith; JWT check; tenant from host)
                   │
              PostgreSQL (single primary)
   tenants · users · questions · answers · votes · follows · notifications · FTS
```
> One DB and one service. This is the **correct v1 for the internal tool**.

---

# Part B — Deep Dives (fix the bottlenecks)

## B1. Read load (FR3)
- **Redis cache-aside**: `t:{tenant}:q:{id}:page1` (question + top answers), **TTL ~60s**, invalidate when answers are posted/edited.
- **Read replicas** for cache misses and listings; **read-your-own-writes** → read from the primary briefly after a write.
- **CDN + S3** for media and static files.
- Why Redis over Memcached: also need **counters, sets, lists, locks** → one technology.
- Trade-off: content is **stale up to the TTL** — acceptable.

## B2. Storage growth & sharding (FR2)
- **Shard key = `tenant_id`** → a tenant's data is co-located → **no cross-shard queries; FKs within a tenant still work** (Citus supports FKs between co-located tables).
- **Tenant catalog**: `tenant_id → shard/cell`, cached at the gateway/app.
- **Row-Level Security (RLS)**: `SET app.tenant_id` per request → a safety net if a `WHERE tenant_id` is forgotten.
- **Huge tenant** → split further by `question_id`: answer→question stays co-located, but **answer→user FK becomes cross-shard → breaks**.
  - Replace with **app-level validation + soft deletes + an async orphan cleaner**.
- Drop FKs on **hot write tables** (votes) even when they would work: each FK check costs a lookup and lock.

**Tenancy models**

| Model | Isolation | Cost | Use |
|---|---|---|---|
| **Shared schema + tenant_id + RLS** | Logical | Lowest | Default |
| Schema per tenant | Medium | Migrations across 1000s of schemas hurt | Usually skip |
| **DB per tenant** | Strongest | Highest | Enterprise / regulated |

> **"FKs are feasible?"** → Yes while data is co-located (sharding by tenant keeps most valid); across shards or services, use app-level integrity + soft deletes.

## B3. Voting (FR4) — final design

### At our scale (≤ tens of millions of users): **state-based recount**

**Storage**
- **Postgres `votes`** = **source of truth**, one row per user per item; value **+1 / −1 / 0** (never delete → removals stay visible to the flusher).
- `answers.vote_count`, `questions.vote_count` = **persisted totals** (sorting, cold cache, search indexer, reports).
- **Redis counter** `votes:{tenant}:answer:{id}` = **live display only** (optional).

**On vote**
1. **Upsert** the vote row (permanent).
2. Redis counter **± difference from the user's previous vote** (none→up **+1**, up→down **−2**, up→removed **−1**).

**Flusher** — a **background worker of the Q&A service**, every ~5 s
1. **Find changed items**: `DISTINCT target_id FROM votes WHERE updated_at > last_run − 10s` (index on `updated_at`).
2. **Recount each changed item over ALL its votes**: `SUM(value) ... GROUP BY target_type, target_id` (index on `(tenant_id, target_type, target_id)`).
3. Write totals → `vote_count`; write the same totals → Redis (**fixes drift**).
4. Save **`last_run`** in `flusher_state(shard_id, last_run)` (= the **sequence point**).

**Why it works**
- Hot row updated **once per 5 s** instead of 600×/s → **hot-row problem solved**.
- **Idempotent**: it writes absolute totals, so double runs/failover are harmless; the **10 s overlap** catches late commits.
- Recount over all votes (not just recent) is needed: a **vote change** (up→down) overwrites the row; summing only recent rows would compute 0 instead of −2.
- **Batched**: one run = ~2 SQL statements + 1 pipelined Redis write for all changed items.
- **One active flusher per shard** + a **standby via lock** (Postgres advisory / Redis lock); split by `hash(target_id) % N` only if needed.
- Redis lost? Rebuilt from `votes` by the flusher/on a cache miss → **nothing lost**.
- **No live requirement?** Drop the Redis counter; show `vote_count` + **optimistic UI** for the voter (others see it ≤5 s later).
- Cost ∝ **votes of the changed items**, **not table size** (indexed) → fine at ~600 votes/s.

### At billion-user scale (~1.2M votes/s): **event-based deltas**
Recount breaks: a viral item with 10M votes is **re-read every 5 s**; millions of changed items per window; ~36T rows/yr; the `updated_at` index becomes a hotspot.

```
Vote ─► Votes store (Cassandra/DynamoDB, key (target_id, user_id))
        write new vote + get previous value → delta (+1 / −2 / −1)
     ─► Kafka {target_id, delta}  (partitioned by target_id)
     ─► Stream aggregator (Flink / Kafka Streams)
          sum deltas per target per 1–5 s window
          Redis INCRBY, DB vote_count = vote_count + Δ   (one write per target per window)
          checkpoint Kafka OFFSET with state (exactly-once)
```
- **Each vote is processed once**; the **Kafka offset = sequence number** for crash recovery.
- **Sharded counters** (`a812:0..15`) for extreme hot items.
- Recount becomes an **offline audit** (nightly Spark job), not the live path.

| Scale | Design |
|---|---|
| ≤ tens of millions of users (**this B2B product**) | Votes table + **periodic recount** of changed items |
| Hundreds of millions to billions | **Delta events → Kafka → stream aggregator**, offsets checkpointed |

**Why not Cassandra counters (at either scale)**: **not idempotent** (a timed-out increment can't be safely retried), can't store an offset atomically with the counter, counter writes do a read-before-write, deleting a counter and incrementing again is undefined. Their durability is wasted — the truth is already in `votes`.

## B4. Async backbone: **CDC + Kafka**
**Problem solved**: in v1, one "post answer" request did **all derived work synchronously** (notifications, search, feed) →
1. latency grows with followers, 2. **partial failures**, 3. the **dual-write problem** (DB succeeds, queue/ES fails → inconsistent), 4. tight coupling.

**Fix**
- The request **only commits to Postgres**.
- **Debezium** reads the **WAL** → publishes one event per committed change to **Kafka** (key = tenant_id / question_id → ordering).
- **Independent consumers** (search, feed, notifications) process, **retry and replay** on their own.

Why CDC / outbox over dual writes: an event exists **iff** the commit happened.
Why Kafka over RabbitMQ/SQS: **multiple consumers of the same stream, replay, per-partition ordering**.

## B5. Search (FR7) — **Elasticsearch**
**ES = a read-only copy shaped for search; never the source of truth.**

**Write path**
```
Post question ─► Q&A svc ─► Postgres ─WAL─► Debezium ─► Kafka ─► Search Indexer ─► ES
                 (indexer denormalizes: title, snippet, topic names, author name,
                  answer_count, vote_count; counts refreshed in batches)
```
**Read path**
```
GET /search?q=… ─► Gateway ─► Search svc ─► ES (match title^3, body
                                                  + filter tenant_id + ACL filter
                                                  + rank: BM25 × log(votes) × recency)
                                           ◄── hits render the results page (NO DB calls)
Click result ─► GET /questions/{id} ─► Q&A svc ─► Redis/Postgres   (ES not used)
```
- Displaying efficiently: **denormalized docs (no N+1)**, **`search_after` cursors**, **highlighting**, typeahead via **edge n-grams / completion suggester** + client debounce + per-tenant prefix cache, cache page 1 of hot queries (30–60 s).
- **Multi-tenant layout**: **shared index + `routing=tenant_id` + mandatory filter**; **dedicated index** for big tenants (index-per-tenant for all → **shard explosion**).
- Why ES over Postgres FTS: boosting, fuzzy, synonyms, **function_score**, suggesters, offloads OLTP. Over Solr: ecosystem / managed options.
- Lost ES? **Reindex** from Postgres or **replay Kafka**.

## B6. Feed (FR6) — **hybrid fan-out**
- **Core data stays in Postgres.** The feed is **new, derived data** created by **fan-out on write** (~**200× core write rate**).
- **Fan-out on write (default)**: a feed worker consumes `answer.created`/`question.created` → looks up followers → writes a feed entry per follower.
- **Fan-out on read for "celebrity" sources** (company-wide topic, 100K followers) → pull at read time and merge.
- **Ranking**: top ~200 candidates re-ranked by **engagement × affinity × recency decay**; **dedup by question_id**.

**Feed entry = pointers + reason (no content)**
```sql
feed_by_user (tenant_id, user_id, created_at timeuuid, item_type, question_id,
              answer_id /*null for NEW_QUESTION*/, reason, actor_id,
              PRIMARY KEY ((tenant_id, user_id), created_at))
  CLUSTERING ORDER BY (created_at DESC)  TTL 30 days
```
| user | created_at | item_type | question | answer | reason |
|---|---|---|---|---|---|
| u1 | 10:05 | NEW_ANSWER | q55 | a812 | question:q55 |
| u1 | 09:40 | NEW_ANSWER | q31 | a790 | user:u9 |
| u1 | 09:12 | NEW_QUESTION | q60 | null | topic:kafka |

**Read**: Cassandra (latest 50) → dedup/rank → **Redis MGET** cards (question + answer preview) → misses from Postgres → MGET live counts → 20 cards.
- **Don't embed content**: fan-out multiplies storage; **edits/deletes/moderation/counts** would require rewriting millions of copies.
- **Don't delete on read**: refresh/multi-device; doubles the write load; **Cassandra tombstones** slow reads. Use a **TTL** + read only the newest ~200; track **seen** separately (`last_seen_at` cursor / **Redis set or Bloom filter**) and demote in ranking. Deleted content → **skip at hydration** (lazy cleanup).

**Store: Cassandra** (+ Redis list of the latest ~500 for active users)
- Why: huge volume of small writes, **single access pattern** (partition `(tenant,user)`, clustered by time), **TTL expiry**, linear scale.
- Why not Postgres: derived/rebuildable (no ACID needed), mass deletes → **vacuum/bloat**, eats OLTP headroom. (OK for small scale — say so.)
- Why not Redis only: memory cost, weak durability. Why not DynamoDB: equivalent; pick it if AWS-only/managed.
- Caveats: **tombstones**, **partition size** (bucket by month), denormalize (no joins).

## B7. Notifications (FR8)
- Consumer of Kafka events → **Cassandra inbox** `(tenant_id, user_id)` clustered by time, TTL; **unread count in Redis**.
- Delivery: **WebSocket/SSE** to online users; **batched email/Slack digests** otherwise.
- Wins: no in-request write amplification; posting never fails due to notifications.

## B8. Service split, auth & tokens

**User data vs Q&A data — separate DBs?** **Yes** → an **Identity service** owns users, tenants, SSO config, roles.
- Why: **PII/credential isolation** (encryption, audits, GDPR), different access patterns, login survives Q&A incidents, reusable across products.
- Cost: **no joins** → keep a **`user_profiles_snapshot`** in the Q&A DB, fed by `user.updated` events + a Redis cache; renames are **eventually consistent**.
- Early internal tool: one Postgres, **separate schemas** — draw the boundary now.

**Auth at the API gateway**
1. Resolve the tenant from host/custom domain (catalog).
2. Redirect to the **tenant IdP (OIDC/SAML)**; JIT provisioning / **SCIM** sync.
3. Identity issues a **short-lived access JWT (~15 min)** (`sub, tid, roles, scopes, iss, aud, exp, jti`) + an **opaque, revocable refresh token** (HttpOnly cookie).
4. Gateway: verify the signature with **cached JWKS** (no network call), check `exp/iss/aud`, **`tid` == host tenant** (blocks cross-tenant token reuse), **`jti` denylist** in Redis, **per-tenant rate limits**.
5. **Coarse authorization at the gateway** (route → role/scope); **fine-grained in the owning service** ("can I edit this answer?") via a shared policy library / **OPA**.
- Revocation trade-off: JWT is stateless → **short TTL + denylist**; real revocation happens at refresh.

**Passing tokens across microservices**

| Option | Pros | Cons |
|---|---|---|
| Forward the user JWT | Simple | Over-broad, replayable everywhere |
| **Gateway-signed internal context token** (uid, tid, roles, short TTL) | External token never enters the mesh | Gateway signing key is critical |
| **Token exchange (RFC 8693)** | Least privilege per downstream (`aud`) | Extra hop |

- Recommended: **mTLS (service mesh / SPIFFE) = which service** + **internal signed token = which user/tenant**; token exchange for sensitive calls.
- **Async (Kafka)**: put **tenant_id, actor_id, correlation_id in headers — never tokens** (they expire before consumers run).

## B9. Tenant isolation across ALL stores & noisy neighbours
**Rule: every store holding tenant data must meet that tenant's isolation tier** (Postgres, ES, Cassandra, Redis, S3, **Kafka retention**, backups, logs).

| Tier | Postgres | ES | Kafka | Cassandra/Redis |
|---|---|---|---|---|
| **Standard** | Shared shard + RLS | Shared index + routing + filter | Shared topics, tenant_id in key/headers | Shared, tenant-prefixed keys |
| **Enterprise** | Dedicated DB | **Dedicated index** | Shared / dedicated topics + ACLs | Shared |
| **Regulated / residency** | Dedicated, in region | **Dedicated regional cluster** | **Regional cluster** | Regional |

- **Cell-based architecture**: a cell = a full stack; the shared cell holds many tenants, regulated tenants get their own regional cells; the **catalog routes tenant → cell** → upgrading a tier = migration + routing change; **blast-radius control**.
- Noisy neighbours: **per-tenant rate limits/quotas**, move big tenants via the catalog, per-tenant Kafka keys, **tenant_id on every metric/log** (per-tenant SLOs, billing), optional **BYOK** encryption.

---

## Final Architecture
```
Client ─► CDN (S3 media) ─► API Gateway (JWT verify, tid check, per-tenant rate limit)
                                 │ mTLS + internal user-context token
   ┌──────────────┬──────────────┼──────────────┬──────────────────┐
Identity Svc   Q&A Svc        Feed Svc       Search Svc      Notification Svc
   │              │ (+Flusher)    │              │                  │
Postgres       Postgres        Cassandra     Elasticsearch       Cassandra
(users,        (sharded by     + Redis       (routing by         (inbox)
 tenants,SSO)   tenant_id,RLS)  (hot feeds)   tenant_id)          + WebSocket
   │              │                              ▲
   │              │   Redis: page cache, live vote counters, denylist, seen-sets
   │              └── Debezium CDC ──► Kafka ──┬─► Search indexer
   └── user.updated ─────────────────► Kafka   ├─► Feed fan-out workers
                                               └─► Notification workers
```

## Store Selection Summary

| Store | Introduced | Why (and why not others) |
|---|---|---|
| **PostgreSQL** | FR1 | Relational, **transactions, constraints**; write volume doesn't need NoSQL |
| **Redis** | B1, B3 | Cache, live counters, locks, rate limits, seen-sets (> Memcached: data structures) |
| **Kafka + Debezium CDC** | B4 | Consistent events (no dual writes), multiple consumers, **replay** |
| **Elasticsearch** | B5 | Relevance, typeahead, offloads OLTP (> Postgres FTS at scale) |
| **Cassandra** | B6, B7 | Very write-heavy, single access pattern, **TTL** (feeds, inboxes) |
| **S3 + CDN** | B1 | Media |

## Cassandra vs NoSQL vs RDBMS (quick table)

| | RDBMS (Postgres) | Cassandra | Document (Mongo/DynamoDB) |
|---|---|---|---|
| Model | Relational, joins, ad-hoc | Wide-column, **query-first tables** | Documents, flexible schema |
| Transactions | **Full ACID** | Single-partition lightweight transactions only | Single-document (multi-document limited) |
| Writes | Good; scale via sharding | **Excellent, linear** | Good |
| Consistency | Strong | **Tunable** | Tunable / strong per item |
| Pain | Resharding, cross-shard | **Tombstones**, counters, fixed access patterns | Hot partitions, join-like queries |
| Here | **Core Q&A, votes, users** | **Feeds, inboxes, (billion-scale votes)** | Alternative to Cassandra on AWS |

---

## Interview Follow-ups → Where Answered

| Follow-up | Section | One-liner |
|---|---|---|
| FKs in an RDBMS feasible? | B2 | Yes while co-located (shard by tenant); app-level + soft deletes across shards/services |
| Display search results efficiently? | B5 | Denormalized ES docs, no N+1, `search_after`, suggesters, cache hot queries |
| User data and Q&A in separate DBs? | B8 | Separate (PII, scaling, failure isolation); profile snapshot via events |
| Auth at the gateway? | B8 | SSO → short JWT; gateway verifies with JWKS, **tid == host**, denylist; coarse authz at gateway, fine authz in services |
| Tokens across services? | B8 | mTLS + gateway-signed internal token; token exchange for sensitive calls; no tokens in Kafka |
| Cassandra vs NoSQL vs RDBMS? | Tables above | Pick per access pattern; Cassandra only for write-heavy derived data |
| SQL vs NoSQL by use case | Part A, B6 | Core = SQL (relational + transactions); feeds = Cassandra |
| Capacity estimation | §3 | Writes small; reads, fan-out, hot rows are the real problems |
| Search & feed generation | B5, B6 | CDC → ES; hybrid fan-out into Cassandra, hydrate from cache |

## Revision Cheat-Sheet
- **tenant_id everywhere from day one**; **shard by tenant**; **RLS** as a safety net.
- Start **monolith + Postgres**; add a store **only when a bottleneck forces it**, and name the bottleneck.
- **Votes**: table = truth; **flusher recounts changed items** every 5 s (idempotent, hot-row fix); at billion scale → **deltas via Kafka + Flink with offsets**.
- **CDC > dual writes**. Kafka for **fan-out to many consumers + replay**.
- **ES is a read copy**, fed by CDC; results render from ES alone.
- **Feed = pointers + reason**, TTL, never delete on read, hydrate from Redis.
- **Auth**: SSO → short JWT + refresh; **tid must match host**; mTLS + internal token between services.
- **Isolation tiers + cells**, applied consistently to **every** store.
