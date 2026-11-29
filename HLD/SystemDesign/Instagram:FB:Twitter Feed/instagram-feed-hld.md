# HLD: Instagram / Social Network News Feed

> **Time budget (60 min):** ~5 min requirements, ~3 min estimates, ~5 min APIs, ~10 min HLD, then **~10 min per deep dive** (feed, celebrity, own-post, likes/comments). **Name all scope items in the first 2 minutes.**

---

## 1. Requirements

**Functional**
- **Create post**: text, image, video
- **Follow / unfollow** users
- **Home feed**: posts from followed users, **reverse-chronological**, paginated
- **Like / unlike, comment**, and view likes and comments

**Non-functional**
- **1B DAU**, **read-heavy** (about 100 feed reads per post)
- **High availability** over consistency: **eventual consistency, under 1 min freshness**
- **Read-your-own-writes**: the author sees their own post **immediately**
- **Feed read latency: p99 under 500ms** (about 200ms at p50)

> ⚠️ **Freshness** (time until a post reaches followers) and **read latency** (time for `GET /feed` to return) are **different NFRs**. Don't mix them up.

---

## 2. Entities

`User` · `Post` · `Follow (follower → followee)` · `FeedEntry` · `Like` · `Comment` · `Media (S3 object)`

---

## 3. Back-of-the-envelope

| Metric | Estimate |
|---|---|
| Posts/day | 1B DAU × 10% post once a day → **100M/day, about 1.2K/s** |
| Feed reads/s | 1B × 10 opens a day / 86,400 → **about 116K/s, ~230K/s at peak** |
| Fan-out on read cost | 230K/s × 500 followees → **more than 100M DB queries/s** ❌ |
| Likes | 1B × 20 a day → **20B/day, about 7T rows/year, about 700TB/year** |

> Likes are capped by **user actions** (DAU × likes per user), **not** posts × likers. Engagement follows a **power law**.

---

## 4. API design

All requests carry **`Authorization: Bearer <token>`**. The **caller's user ID comes from the token**, never from the body or path.

```
POST   /v1/media/upload-url              → { upload_url (pre-signed), media_key }
POST   /v1/posts   {text, media_keys[]}  → 201 { post_id }   (Idempotency-Key header)
POST   /v1/users/{id}/follow             → 200
DELETE /v1/users/{id}/follow             → 200
GET    /v1/feed?limit=20&cursor=<opaque> → { posts[], next_cursor }
POST   /v1/posts/{id}/like               → 200 (idempotent)
DELETE /v1/posts/{id}/like               → 200
POST   /v1/posts/{id}/comments {text}    → 201 { comment_id }
GET    /v1/posts/{id}/comments?cursor=   → { comments[], next_cursor }
```

- **GET for reads**: it's **safe and idempotent**, so it can be **cached** by CDNs, proxies and clients and **retried** freely. Parameters go in the **query string**, never in a body.
- **Return `post_id`**: the client **renders the post immediately** and can deep-link to it.
- **Idempotency-Key**: a mobile **retry** after a timeout doesn't create a **duplicate post**.
- **Opaque cursor + `next_cursor`**: you can change pagination internally without breaking clients.

---

## 5. High-level architecture

```mermaid
flowchart LR
  C[Client] -->|1. get pre-signed URL| GW[API Gateway]
  C -->|2. upload directly| S3[(S3)]
  S3 --> CDN[CDN]
  GW --> PS[Post Service]
  GW --> FS[Feed Service]
  GW --> GS[Graph Service]
  GW --> ES[Engagement Service]

  PS -->|TransactWriteItems| POSTS[(posts)]
  PS -->|same txn| FEED[(feed)]
  POSTS -->|DynamoDB Streams| SQS[[SQS fan-out jobs]]
  SQS --> W[Fan-out Workers]
  W -->|read followers| FOLLOWS[(follows + GSI)]
  W -->|batch write| FEED
  POSTS -->|celebrity posts| CC[(Redis: celebrity timelines)]

  FS --> FEED
  FS --> CC
  FS --> PC[(Redis: post cache)]
  GS --> FOLLOWS

  ES --> LIKES[(likes)]
  ES --> COMMENTS[(comments)]
  LIKES -->|Streams → Lambda| R[(Redis counters)]
  R -->|flush 15–30s| POSTS
```

**How the pieces interact**
- **API Gateway**: auth, **rate limiting**, routing to services
- **Post Service**: writes the post and **the author's own feed entry** in **one transaction**, and returns `post_id`
- **DynamoDB Streams → SQS → Fan-out Workers**: **async** fan-out to followers' feeds
- **Feed Service**: reads the precomputed feed, **merges celebrity posts**, and **hydrates** post IDs from the cache
- **Engagement Service**: likes and comments; the counts are **derived asynchronously** from streams

---

## 6. Data stores and key design

**Why DynamoDB (over self-managed Postgres)**
- **Managed auto-sharding** and replication, with no operational burden of resharding
- **Horizontal scaling** for billions to trillions of rows
- All access patterns are **key-based**, so you don't need joins
- Trade-off: **no ad-hoc queries**. You must **design keys for access patterns upfront**.

| Table | PK | SK | Access pattern |
|---|---|---|---|
| **posts** | `post_id` | — | get a post by ID |
| posts **GSI** | `user_id` | `post_id` (Snowflake) | a user's posts, **newest first** (profile, celebrity pull) |
| **follows** | `follower_id` | `followee_id` | who do I follow, do I follow X? |
| follows **GSI** | `followee_id` | `follower_id` | **who follows X** (needed for fan-out) |
| **feed** | `user_id` | `post_id` (Snowflake) | my feed, newest first |
| **likes** | `post_id` | `user_id` | **deduped** likes, "did I like this?" |
| **comments** | `post_id` | `comment_id` (Snowflake) | a post's comments, paginated |

- **Snowflake IDs** (timestamp + machine + sequence): **unique and time-sortable** in 64 bits. They solve **sort-key collisions** and **cursor ties** together.
- ⚠️ **GSIs are eventually consistent only**: a new post can be **briefly missing from the author's own profile**. Fix it with a client-side optimistic insert, or by reading the base table.
- **Counts** (followers, likes) are **denormalized counters**, **never** computed by `COUNT` queries on each view.
- ⚠️ **Hot GSI partitions** (a celebrity's follower GSI) can **throttle and back-pressure** writes to the base table.

---

## 7. Media upload

- The client gets a **pre-signed S3 URL** and **uploads directly to S3**
- **Why:** **gigabytes of video never touch the app servers**, so you save bandwidth and the servers stay small and cheap
- **Async transcoding** produces multiple resolutions, and the files are served through a **CDN**
- The post stores **media keys/URLs**, never the bytes

---

## 8. Feed generation: the core trade-off

| | **Fan-out on read** (pull) | **Fan-out on write** (push) |
|---|---|---|
| How | At read time, query every followee's posts and **merge** | At post time, **write the post ID** into every follower's feed |
| Read cost | ❌ ~500 queries per load, **p99 = slowest call** | ✅ **one partition query** |
| Write cost | ✅ 1 write | ❌ **N writes**, where N = followers |
| Pagination | ❌ re-merge for every page | ✅ simple cursor |
| Breaks when | the reader follows **many** accounts | the poster has **many** followers |

- The system is **read-heavy**, so do the heavy work **on write**. That makes **fan-out on write the default.**
- **Feed table**: **one item per entry** (`user_id`, `post_id`).
  - ❌ **Not a list in one item**: the **400KB item limit**, plus **lost updates** when concurrent prepends race
  - ❌ **Not `created_at` as the sort key**: two posts in the **same millisecond overwrite** each other
- **Feed is derived data (a cache), not the source of truth.** Bound it with **TTL** or a **cap of ~500–1,000 entries per user**. **Don't archive it.** Past the cap, **rebuild with fan-out on read** from `posts`.
- **Hydration**: the feed holds **IDs only**. Fetch content with **batch reads from the Redis post cache**, falling back to `BatchGetItem` on `posts`.

---

## 9. The celebrity problem: **hybrid fan-out**

- A celebrity with **100M followers** causes **100M writes per post** and **misses the 1-min freshness** target
- **The flag goes on the poster**: `is_celebrity` on the **user account** (set when followers pass a **~100K–1M threshold**)
  - ❌ **Not on each follow edge**: that means 100M flags to maintain, and you **still fan out** to most followers

**Write path**
- **Normal user** posts: **fan-out on write** to every follower
- **Celebrity** posts: **no fan-out**. Write only to `posts`, plus the **Redis celebrity timeline** (`celebrity_id → latest N post IDs`).

**Read path (`GET /feed`)**
1. Read the **precomputed feed** (posts from normal users)
2. Get the **celebrities I follow** (usually **only 5–50**, and cached)
3. Pull their **latest posts from Redis**
4. **Merge by Snowflake ID**, **dedupe**, and return the top `limit`

- **Why this works:** push to the *many* normal followers, pull from the *few* celebrities. Each method is used **only where it's cheap**.
- **Edge case:** when a user **crosses the threshold**, old posts are already fanned out and new posts are pulled. **Dedupe by `post_id`** during the merge.

---

## 10. Read-your-own-post

- Write the post **and the author's own feed entry** in **one `TransactWriteItems`**, **synchronously**
- **Followers** get the post **asynchronously** through the fan-out pipeline
- ❌ **Don't** write the author's own entry from the Streams event: Streams are **async**, so that **breaks** read-your-own-writes
- The client also **renders optimistically** using the returned `post_id`

---

## 11. Atomicity: event-driven fan-out

- **Problem:** writing to the DB and then to SQS is a **dual write**. If the service **crashes in between**, the post is saved but **never fanned out**.
- **Fix:** a **change-data-capture** pattern. Commit to DynamoDB, let **DynamoDB Streams** emit the event, and have a consumer **enqueue the fan-out job**.
  - The general name is the **transactional outbox pattern**
  - It guarantees **fan-out if and only if the post was committed**

---

## 12. Fan-out workers

- **Async** through **SQS**: `POST /posts` **returns immediately**
- **Chunk large jobs**: split the follower list into **chunks of ~thousands** across **many workers**
  - ❌ 10M followers per worker means **hours per chunk**. Size chunks with arithmetic.
- **Idempotent for free**: the feed's **(`user_id`, `post_id`) key** makes **retries harmless**, because the same item gets overwritten
- **Dead-letter queue (DLQ)** for **poison messages**; use **visibility timeouts** for crashed workers
- **Optional:** skip fan-out to **inactive users**, and rebuild their feed on their next login

---

## 13. Pagination

- ❌ **Timestamp cursor**: **ties** at the page boundary. `<` **skips** posts, and `<=` **duplicates** them.
- ✅ **Compound cursor** `(created_at, post_id)` with a **tuple comparison**, **or**
- ✅ **Snowflake `post_id` alone** as the cursor: `WHERE post_id < :cursor` (**unique and time-ordered**, the production default)
- Return it as an **opaque base64 token** together with **`next_cursor`**

---

## 14. Likes and comments

**Likes: dedupe through the key**
- **likes table**, PK `post_id`, SK `user_id`. **One row per like.** The **row existing is the like.**
- Like: `PutItem` with **`attribute_not_exists(user_id)`**, an **atomic conditional write**
  - Double-taps, retries and races: **exactly one succeeds**, and the rest are no-ops (return 200)
- Unlike: `DeleteItem` with `attribute_exists(user_id)`
- ❌ **Don't** store likes or comments on the **feed table**: it's a **TTL cache**, **celebrity posts aren't in it**, and **comments are public**
- **"Did I like this?"**: one **`BatchGetItem`** on (`post_id`, `my_id`) for each feed page

**Like counts: derived, eventually consistent**
```
likes table ──Streams──▶ Lambda / KCL ──▶ Redis HINCRBY ──flush 15–30s──▶ posts.like_count
   INSERT → +1     REMOVE → −1     rejected put → no event → no change
```
- **Redis doesn't read Streams.** A **Lambda trigger** (or a **KCL worker**) consumes the stream and calls Redis.
- **Redis structures:**
  - **Hash** `post:{id}` → `likes`, `comments`, `last_seq`, updated with **`HINCRBY`**
  - **Set** `dirty_posts` (**`SADD`**), so the flusher `SPOP`s only the posts that changed and doesn't scan everything
  - A **Lua script** makes the increment, the `last_seq` update and the `SADD` **atomic and replay-safe**
  - In **Redis Cluster**, use **hash tags** `{id}` so a script's keys share one slot
- ❌ **Redis Streams (`XADD`) isn't needed**: DynamoDB Streams already carries the events, so it would be a **redundant second queue**

**Comments**
- **comments table**, PK `post_id`, SK `comment_id` (**Snowflake**), with attributes `user_id`, `text`, `created_at`
- Pagination: `Query PK=P, SK < :cursor, ScanIndexForward=false, Limit=20`
- **Viral post** hot partition: **write sharding** (`post_id#0..9`), reading all shards in parallel

---

## 15. Failure modes

| Failure | Impact | Mitigation |
|---|---|---|
| **Redis counter crashes** | Liking **still works** (DynamoDB first); counts slightly stale | Reads **fall back** to `posts.like_count`; **replay Streams** from the **last flush checkpoint** (24h retention) |
| **Stream replay** (at-least-once) | **Double-counting** | Store `last_seq` per post in Redis and skip `seq ≤ last_seq` |
| **Redis replication lag** | Last ~1s of writes lost on failover | **Redis Cluster replicas + AOF `fsync everysec`**, which narrows but doesn't close the gap |
| **Any counter drift** | Wrong counts | **Reconcile job** recounts the likes table and corrects `posts.like_count` |
| **Fan-out worker dies** | Partial fan-out | SQS **redelivers**; writes are **idempotent**; **DLQ** after N tries |
| **Crash between DB write and enqueue** | Post never fanned out | **Streams / outbox**: no dual write |

> **Principle:** the **table is the source of truth**. Counters and feeds are **derived** and can always be **rebuilt**.

---

## 16. Storage scaling

- **Likes: about 7T rows and about 700TB a year.** Single-key access means it **scales horizontally**. The real concern is **cost**.
  - **Tier by age**: likes on posts older than 6–12 months go to **DynamoDB Standard-IA** or **S3/Parquet**
  - Keep the **count hot** and the **rows cold**
  - At PB scale, consider **Cassandra/ScyllaDB** (Meta uses **TAO**)
- **Feed**: **TTL or a cap**, never archived (it's **derived**)

---
