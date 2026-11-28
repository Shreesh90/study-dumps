# Design Shazam — HLD Interview Revision Guide

> **Prompt:** A user sends a short audio clip (or live stream) from their phone; return the song's metadata. **No ML model.**
> **Hidden requirement:** only **one admin** uploads songs; millions of users only **query**. The write path does **not** need async scaling.

This guide follows the order you should present things in the interview. Each section ends with a **"Say this"** line and includes the clarifications from our discussion.

---

## 0. Interview roadmap (45 min)

| Time | Section | What to focus on |
|---|---|---|
| 0–5 | **1. Requirements** | Ask **who uploads** and how often; clip length, noise, QPS, latency, no ML |
| 5–8 | **2. Estimates** | ~1T index entries, ~8 TB index, **~5M lookups/s → the fan-out insight** |
| 8–13 | **3. Fingerprinting** | Brief theory: spectrogram → peaks → pair hashes → **offset voting** |
| 13–20 | **4. APIs + HLD** | **Client-side fingerprints**, `algo_version`, read vs write path, **simple ingestion** |
| 20–30 | **5. Storage** | Four stores, **inverted index**, **hash vs songId sharding** |
| 30–40 | **6. Search optimization** | **This decided the strong-hire result.** `H × L × S` framing, 5–7 strategies |
| 40–45 | **7. Wrap-up** | Failures, re-indexing, accuracy, follow-ups |

**Lessons from past rounds**
- ❌ A candidate was **rejected for over-engineering an async, scaled ingestion path** without asking who writes. **Ask first.**
- ✅ A **strong hire** was "slightly clueless" at first but pivoted to **narrowing the song search space** and offered 5–6 strategies.
- ⏱️ When time runs short, **cut algorithm depth, not search optimization**. Staying at architecture level is acceptable.
- 🗣️ Give a **trade-off for every choice**.

---

## 1. Requirements

### 1.1 Clarifying questions (ask these first)

| Ask | Assumption (say it out loud) | Why it matters |
|---|---|---|
| Catalogue size? | **~50M songs** | Sets the index size |
| Clip length? | **5–10 s** (later: adaptive, see §3.6) | Number of hashes per query |
| Noisy clips (bar, car)? | **Yes** | Representation must be **noise-robust**, so exact byte hashing of audio is ruled out |
| Query QPS? | **~100M queries/day** | This is the hot path |
| **Who uploads songs, and how often?** | **One admin / label feed, a few thousand per day** | **Writes are rare → keep ingestion simple** |
| Latency target? | **~2–3 s** after the clip ends | Index lookups must be fast |
| ML allowed? | **No** | Classic **audio fingerprinting** |

> **Say this:** "This is heavily **read-skewed**. I'll spend my scaling effort on the **read path**; ingestion can be a simple batch job."

### 1.2 Functional requirements
**In scope**
1. User sends an audio clip or stream → receives **song metadata** (title, artist, album, cover art).
2. Admin **adds songs** to the catalogue.
3. If there is no confident match, return **"no match"** instead of guessing.

**Out of scope (say so):** user accounts, history, lyrics, recommendations, **live versions / remixes (pitch or tempo changed)**, **humming**. History can be a stretch goal.

### 1.3 Non-functional requirements
- **Low latency:** p99 under ~3 s.
- **High availability for reads**; ingestion can be briefly down without users noticing.
- **Noise-robust accuracy**, with **precision over recall**: "no match" beats a wrong song.
- **Horizontally scalable** read path.
- **Eventual consistency** is fine: new songs can take minutes to become searchable.

---

## 2. Back-of-envelope estimates

| Quantity | Calculation | Result |
|---|---|---|
| Song length | ~3.5 min | ~210 s |
| Hashes per song | ~100 hashes/s × 210 s | **~20K hashes per song** |
| Total index entries | 50M × 20K | **~1 trillion** |
| Index size (naive) | 12 B/entry (hash 4 + songId 4 + offset 4) | ~12 TB |
| Index size (packed) | ~6–8 B/entry (hash is the key, not repeated) | **~6–8 TB** |
| Index size (compressed) | delta + varint ≈ 3–4 B/entry | ~3–4 TB |
| Raw audio | 50M × ~5 MB | **~250 TB** → object storage |
| Metadata | 50M × ~1 KB | **~50 GB** → fits one SQL primary |
| Query QPS | 100M/day | ~1.2K avg, **~5K peak** |
| **Lookups/s** | 5K QPS × ~1,000 hashes per 10 s clip | **~5M index lookups/s** |

> **Key insight to say out loud:** "Every query fans out into ~1,000 index lookups, so we're at ~5M lookups per second. The index has to be **sharded and in memory**, and this is why **search-space narrowing** matters (§6)."

---

## 3. Audio fingerprinting: the algorithm (keep it ~90 s in the interview)

From Avery Wang (2003), *"An Industrial-Strength Audio Search Algorithm."* You don't need the maths. Know the **pipeline** and **why each step exists**.

### 3.1 Pipeline

```
Audio clip → Spectrogram (FFT) → Constellation (peaks) → Hash pairs (f1, f2, Δt) → Offset voting
            └──────────── same steps at ingestion and query time ────────────┘   └ query only ┘
```

**Step 1: Spectrogram.** Audio is a **waveform** (amplitude over time). Convert to mono and **downsample** (~11 kHz). Run an **FFT** over short overlapping windows (an **STFT**). The result is a **spectrogram**: a grid of **time × frequency**, where each cell holds energy.

**Step 2: Constellation map (peak picking).** Keep only **local maxima**, the points louder than their neighbours, giving a sparse "star map". This is **noise-robust**: background noise rarely removes the strongest peaks. **Amplitude is discarded**, so volume does not matter.

**Step 3: Combinatorial hashing.** A single peak (e.g. "440 Hz") is far too common to be useful. Instead:
- Each peak is an **anchor point**.
- Pair it with up to **F** peaks (the **fan-out**, ~5) inside a **target zone** ahead of it.
- Each pair becomes **`hash = (f1, f2, Δt)`**, packed into ~32 bits, and is stored as **`hash → (songId, t_anchor)`**.

Why it works:
- **Specificity:** a pair is far rarer than a single peak → short posting lists → fast lookup.
- **Time-invariance:** `Δt` is relative, so the hash is the same wherever the user starts recording.
- **Trade-off:** fan-out makes storage **~F× larger** in exchange for specificity and robustness.

**Step 4: Matching via offset voting.** See §3.7.

### 3.2 Target zone and fan-out (discussion)
- It is **not** "the next 5 points in a line". The **target zone** is a box on the spectrogram:
  - **time range:** starts just after the anchor and extends a short way (**typically under ~1–2 s**);
  - **frequency range:** a band around the anchor frequency.
- **Fan-out F** is a **count** (pairs per anchor). **Target-zone width** is a **time window**. They are separate settings that interact through **peak density**: about 20 peaks/s × a 1 s zone gives ~20 candidates, of which you keep the F strongest.
- **Example:** 1,000 peaks × F = 5 → ~5,000 rows in the inverted index.

**Why F ≈ 5 (tunable, typically 5–15)?**

| Fan-out | Storage / lookups | Noise robustness |
|---|---|---|
| Low (2–3) | Cheap | Fragile: a hash survives only if **both** peaks survive, so too few matches remain |
| High (15+) | Index ×F, query lookups ×F | More chances for some pairs to survive |

**Why keep the target zone short?** (1) Both peaks must fall inside the user's short, noisy clip. (2) `Δt` is packed into a **fixed number of bits**.

> **Say this:** "Fan-out trades **index size and lookup cost** against **noise robustness**. I'd tune it with offline experiments on noisy clips."

### 3.3 The target-zone window is only logical
- Each pair is stored as an **independent row**. There is **no window ID** and no group record.
- All pairs from one anchor share the same `t_anchor`, so at match time they vote for the **same Δ**. **The offset histogram does the grouping.**
- **Why not store the window as a unit?** One lost peak would break the whole window. Independent hashes mean **partial survival still counts**.
- **Variant:** **triplet / quad hashes** (e.g. Panako; these can also handle tempo and pitch changes) are more specific but more fragile, since 3–4 peaks must survive.

> **Say this:** "The target zone is only used to **generate** hashes. Each pair is stored **independently** with its anchor time, and **offset voting** does the grouping."

### 3.4 The user's clip goes through the same pipeline
- The clip goes through the **exact same pipeline** (ideally **on the phone**), and each clip hash is looked up in the index.
- **No individual hash is guaranteed to match.** The scheme is **probabilistic**: it only needs a **small fraction** of hashes to survive the noise.

**Worked example:** the clip yields 1,000 hashes and noise destroys 95%. The **50 survivors** all land in **one bin** (song X, Δ = 62.3 s). The other 950 hit random songs at random Δ, about 1–2 votes per bin. **50 vs 2 is decisive.**

**Why some hashes survive:**
- **Peaks are the loudest points.** Noise must be louder at that exact time-frequency cell to displace one.
- **Quantization:** frequencies snap to **FFT bins**, time snaps to **frames**, and Δt is rounded, so tiny variations give the same hash.
- **Small timing misalignment:** use slightly coarse bins or count **neighbouring Δ bins (±1)**.

**Why it rarely returns the wrong song:** a false match needs **many unrelated hashes** to agree on the same song **and** the same offset by chance. The **threshold + runner-up margin** guards against that.

### 3.5 Exact lookups, not nearest-neighbour matching
- Each clip hash is an **exact key lookup** (`index[h]`, **O(1)**). There is **no distance matching**.
- Robustness comes from **quantization + redundancy**, not fuzzy matching. The only fuzziness is **±1 Δ bin in time**.
- **Why not nearest-hash matching?** (1) **ANN** search over 1T entries (LSH, HNSW) is far more expensive. (2) A hash is a packed number: numerically close hashes do **not** sound alike, so numeric distance is meaningless.
- **Alternatives to mention:**
  - **Philips fingerprinting (Haitsma–Kalker):** compares by **Hamming distance**, implemented as **several exact lookups** of the hash and copies with its least reliable bits flipped.
  - **ML embeddings + a vector DB:** this is where ANN fits, but it's out of scope ("no ML").

> **Say this:** "Lookups are **exact key matches**. Noise robustness comes from **quantization and redundancy**; a small fraction of hashes match exactly, and **offset voting** checks that they line up in time."

### 3.6 How long should the clip be? (adaptive, not fixed)
- What matters is **how many clip hashes line up at the same offset**, not the number of seconds. "5–10 s" is a proxy: quiet passages produce few peaks, while a dense chorus may need only 2–3 s.
- Better design: **streaming, confidence-based matching**:
  1. The client sends hashes in **small batches every ~1–2 s**.
  2. The server **keeps the histogram as session state** and adds each batch.
  3. **Early exit** once the top bin clears an **absolute threshold** *and* beats the **runner-up by a margin**.
  4. **Hard timeout** (~15–20 s) → "no match".

### 3.7 Normal (count-only) matching vs offset voting
- **Normal matching:** "How many clip hashes appear in this song?" The highest count wins.
- **Offset voting:** "How many clip hashes appear in this song **at the same relative position**?" Each match votes for **(songId, Δ = t_song − t_clip)**, and the tallest bin wins.

**Example:**

| Clip hash | t_clip | Index entries |
|---|---|---|
| H1 | 0 s | (A, 50 s), (B, 10 s) |
| H2 | 1 s | (A, 51 s), (B, 90 s) |
| H3 | 2 s | (A, 52 s), (B, 33 s) |
| H4 | 3 s | (A, 53 s), (B, 7 s) |

- **Count-only:** A = 4, B = 4 → **a tie**.
- **Offset voting:** A's Δ values are 50, 50, 50, 50 → bin (A, 50) = **4**. B's are 10, 89, 31, 4 → 1 per bin. **A wins**, and the clip starts **50 s** into A.

| Situation | Use |
|---|---|
| **Final decision** (fine stage or single stage) | **Always offset voting** |
| **Coarse shortlist** (§6.5) | **Skip it.** Count-only is cheaper and good enough for a top-K |

Count-only is unsafe for the final answer because it is **biased toward long or dense songs**, which collect more random hits.

### 3.8 Why naive "hash each 1-second window" fails
An exact hash of raw audio bytes changes with **any noise** or a **few ms of misalignment**. Peaks + relative Δt fix both problems. In the interview, it's fine to **start naive and upgrade**, because that shows reasoning.

> **60-second summary:** "Convert audio to a **spectrogram** with an FFT. Keep the **strongest peaks**, which survive noise. **Pair nearby peaks** into hashes of `(f1, f2, Δt)`, which are specific and don't depend on where the clip starts. Store an **inverted index** from hash to (songId, offset). At query time, look up the clip's hashes and **vote on (songId, offset difference)**. The tallest consistent spike wins."

---

## 4. APIs and high-level architecture

### 4.1 Raw audio vs fingerprints from the client
**Decision: fingerprint on the phone and send hashes.**

| | Raw audio | **Fingerprints (hashes)** |
|---|---|---|
| Payload (10 s) | ~880 KB raw / ~80 KB compressed | **~6–8 KB** |
| Server CPU | FFT on every query | **None.** Phones do the work |
| Privacy | You receive the user's ambient audio | **Hashes only**; speech cannot be rebuilt |
| Flexibility | Server can change the algorithm anytime | Old app versions send old-format hashes |

- **Catch:** this couples the app version to the index format. **Fix:** send **`algo_version`** with every request and **tag the index by version**.
- This is **why we keep the raw audio**: to **re-fingerprint** the catalogue when the algorithm changes (§7.2).
- **Hybrid:** web or old clients upload compressed audio to a **server-side fingerprinter**.

### 4.2 APIs

```
# Recognition: MVP (one shot)
POST /v1/recognize
  body: { algo_version: 3, hashes: [ {h: 0x9F3A21C4, t: 0.48}, ... ] }
  resp: { status: MATCHED | NO_MATCH,
          song: { id, title, artist, album, cover_url },
          offset_in_song: 62.3, confidence: 0.91 }

# Recognition: streaming (early exit)
POST /v1/recognitions                      -> { session_id }
POST /v1/recognitions/{id}/chunks          body: { seq, hashes: [...] }
                                           resp: { status: PENDING | MATCHED | NO_MATCH, song? }
#   (or a single gRPC bidirectional stream / WebSocket)

# Metadata
GET  /v1/songs/{id}

# Admin
POST /v1/admin/uploads                     -> { upload_url (presigned), blob_key }
POST /v1/admin/songs                       body: { title, artist, album, ..., blob_key }
                                           resp: 202 { song_id, status: PROCESSING }
GET  /v1/admin/songs/{id}                  -> { status: PROCESSING | LIVE | FAILED }
```

### 4.3 Non-streaming vs streaming, and where the votes live

**Non-streaming:** record 10 s → send once → answer. The user always waits the full 10 s.
**Streaming:** send a piece every ~2 s → the server answers as soon as it is confident (e.g. at 6 s).

**New problem:** the server needs the **votes from earlier pieces** when the next piece arrives. Who remembers them?

| Option | Who remembers the votes? | Pros | Cons | If a server dies |
|---|---|---|---|---|
| **A. Stateless, cumulative** | Nobody. The client **resends all hashes so far** | Simplest; any server can serve any request | **Redundant lookups** (piece 1 is looked up again with every chunk) | Nothing lost |
| **B. Redis session** | **Redis** (`session_id → top-K (songId, Δ) counts`, TTL ~30 s) | Each piece is looked up once; any server can continue | Extra Redis round trip per chunk | Nothing lost |
| **C. Long-lived stream** (gRPC / WebSocket) | **The connected server's memory** | **Fastest**: no repeats, no extra hop | Sticky, connection-aware load balancing | Session lost; re-record a few seconds |

Analogy: A is re-texting every hint to a friend with no memory; B is the friend writing votes in a shared notebook; C is keeping one phone call open with the same friend.

> **Say this:** "Start with a **single 10 s request**. For faster answers, **stream** small pieces and **exit early** on confidence. Keep votes **in memory on a long-lived connection**, since losing a session only costs a few seconds. If mobile networks drop connections a lot, move state to **Redis with a TTL**."

### 4.4 Read path (data flow)
1. The phone records audio, **fingerprints it**, and streams `(hash, t_clip)` plus `algo_version`.
2. The **API gateway** handles auth and rate limiting, then routes to a **Recognizer**.
3. The Recognizer checks the **hot tier** (in RAM); on a miss it **broadcasts** the hashes to the **index shards** (**scatter-gather**).
4. Each shard returns its **top candidates**; the Recognizer merges them and checks the **threshold + margin**.
5. The Recognizer fetches **metadata** (Redis cache → Postgres); **cover art** comes from the **CDN**.

### 4.5 Write path (keep it simple; this is the hidden requirement)
1. The admin gets a **presigned URL** and uploads audio **directly to the blob store**. Large binaries never pass through app servers.
2. The admin calls `POST /admin/songs` with metadata and `blob_key` → `status = PROCESSING`.
3. A **Fingerprinter worker** picks up the job from a simple **jobs table** (polling), reads the audio, writes hashes into a **delta index segment**, and sets `status = LIVE`.
- **No Kafka needed.** "I'd add a queue only if we onboard **bulk label feeds**."
- **Idempotency:** re-ingesting a song deletes its old hashes first.
- **Duplicate check:** run recognition on the new song before indexing; a match means a duplicate.

### 4.6 HLD diagram

```mermaid
flowchart LR
    subgraph READ["Read path (hot, ~5K QPS)"]
        APP["Mobile app<br/>record + fingerprint<br/>(algo_version)"]
        GW["API gateway<br/>auth, rate limit"]
        REC["Recognizer service<br/>scatter-gather, offset voting,<br/>threshold + margin, early exit"]
        HOT[("Hot tier in RAM<br/>regional top songs + trending")]
        SESS[("Redis<br/>session votes, TTL<br/>(streaming option B)")]
        subgraph SHARDS["Index shards: document-partitioned by songId, 3 replicas each"]
            S1["Shard 1<br/>inverted index hash → (songId, t)<br/>+ forward index for verify"]
            SN["Shard N"]
        end
        MC[("Redis cache<br/>song metadata")]
        PG[("Postgres primary + replicas<br/>songs / artists / albums + JSONB")]
        CDN["CDN<br/>cover art"]
    end

    subgraph WRITE["Write path (rare, admin only)"]
        ADM["Admin"]
        UP["Upload API<br/>presigned URL"]
        S3[("Blob store (S3)<br/>raw audio, cold tier")]
        JOBS[("Jobs table<br/>(in Postgres)")]
        FP["Fingerprinter workers<br/>batch job"]
        SEG[("Index segments<br/>immutable + delta")]
    end

    subgraph OFFLINE["Offline jobs"]
        POP["Popularity job<br/>(from query logs)"]
        CMP["Compaction / re-index job"]
    end

    APP -->|"hashes (gRPC stream)"| GW --> REC
    REC --> HOT
    REC -.-> SESS
    REC -->|"broadcast hashes"| S1
    REC -->|"broadcast hashes"| SN
    REC --> MC --> PG
    APP -.-> CDN

    ADM --> UP
    ADM -->|"PUT audio"| S3
    UP --> JOBS
    FP -->|"poll"| JOBS
    FP -->|"read audio"| S3
    FP -->|"write delta"| SEG
    FP -->|"status LIVE"| PG
    SEG -->|"load / mmap"| S1
    SEG -->|"load / mmap"| SN

    POP -->|"build"| HOT
    CMP -->|"merge segments"| SEG
    CMP -->|"re-fingerprint"| S3
```

---

## 5. Storage

### 5.1 Four kinds of data, four stores

| Data | Size | Access pattern | Store |
|---|---|---|---|
| **Raw audio** | ~250 TB | Written once; read only to re-fingerprint | **Blob store (S3)**, cold / infrequent-access tier |
| **Song metadata** | ~50 GB | Read after every match, by `songId` | **Postgres** + read replicas + **Redis cache** |
| **Hash index** | ~4–8 TB | ~5M lookups/s, read-heavy | **Sharded in-memory inverted index** (the hard part) |
| **Session votes** | Tiny, ~30 s life | Read/write per chunk | **Redis with TTL** (option B only) |

### 5.2 Metadata schema

```sql
songs   (song_id PK, title, artist_id FK, album_id FK, duration_s,
         isrc, release_date, cover_url, blob_key,
         status,              -- PROCESSING | LIVE | FAILED
         algo_version, created_at,
         attributes JSONB)    -- flexible / optional attributes
artists (artist_id PK, name, ...)
albums  (album_id PK, title, artist_id FK, cover_url, ...)
```
50 GB fits on **one Postgres primary**; no sharding needed. The **cache hit rate is very high** because popular songs dominate matches.

**Schema evolution (discussion: adding or removing attributes)**
- **Add a column:** `ALTER TABLE songs ADD COLUMN bpm INT;` or `... DEFAULT false`. Since Postgres 11 this is a **metadata-only change**: instant, with no table rewrite.
- **Drop a column** with **expand–contract**: first deploy code that stops reading and writing it, then `DROP COLUMN` (also fast; the column is only marked dropped). **Renames:** add the new column → backfill → switch code → drop the old one.
- Manage changes as **versioned migrations** (**Flyway / Liquibase**).
- **Optional or experimental attributes** → a **JSONB** column (indexed with **GIN** if queried), so they need **no migration**.
- **Cache:** invalidate or **version cache keys** (`song:{id}:v2`) on change.
- **API:** **adding** fields is safe; **removing** fields breaks old apps, so **deprecate** first and remove in a new API version.

**Postgres vs NoSQL for metadata**

| | **Postgres (+ JSONB)** | NoSQL (MongoDB / DynamoDB) |
|---|---|---|
| Adding fields | Instant column or JSONB write | Just write it |
| Old records missing a field | DB default / NULL | **App code must handle it** (read-time defaults or backfill) |
| Relations (artist, album, credits, label) | Joins + foreign keys | Denormalize and sync copies yourself |
| Scale fit | 50 GB, read-heavy, few writes: one primary is plenty | Shines with huge write volume or data far larger than one machine |

"Schemaless" doesn't remove the schema; it **moves it into application code**. → **Postgres + JSONB** wins here, and since most reads hit the cache anyway, the DB choice barely affects query latency.

### 5.3 Hash index schema (inverted index)

```
key:   (algo_version, hash: uint32)
value: posting list → [ (songId: 4B, t_anchor: 2–4B), ... ]   # sorted by songId

example:  0x9F3A21C4 → [ (song7, 12.4s), (song93, 80.1s), (song512, 3.2s) ]
```
- The value is **(songId, time)**, not just songId. **Time is essential** for computing Δ.
- **Physical layout:** packed byte arrays **sorted by songId**, compressed with **delta encoding + varint** (as search engines do), about 3–4 B per entry.

**Two directions (clarified in discussion: "~230 per song seems low")**

| Direction | Question | Number |
|---|---|---|
| Song → hashes (**forward**) | How many hashes does one song produce? | **~20,000** |
| Hash → songs (**inverted**, posting list) | How many (songId, t) entries sit under one key? | **~230 on average** (1T ÷ ~4.3B possible 32-bit keys) |

Both multiply to about 1 trillion entries. The index stores the **inverted** direction.

**Duplicate hashes across songs** are **expected and fine**: one key holds several entries. That is exactly why **one matching hash proves nothing**; only **many hashes agreeing on the same song and Δ** do.

### 5.4 Sharding: by hash or by songId?
This is the classic search-engine choice between a **term-partitioned** and a **document-partitioned** inverted index.

**Option 1: Shard by hash (term-partitioned).** `shard = hash % N`.
```
Recognizer → Shard k: "the ~1000/N hashes you own"   (one batch multi-get)
Shard k → Recognizer: full posting list (songId, t_song) for each hash
Recognizer: does ALL the voting centrally
```
- A song's 20K hashes are **spread across almost every shard** (hash values are effectively random; no signature keeps them together). That doesn't break correctness, because all entries return to **one Recognizer**, which builds the full histogram.
- The shard is a **plain lookup**; it runs no matching logic.

**Option 2: Shard by songId (document-partitioned).** `shard = songId % N`. Each shard holds the **complete inverted index (hash → [(songId, t)]) for its own songs only**.
```
Recognizer → every shard: all ~1000 hashes (with t_clip)    (one batch call)
Each shard (one worker from a thread pool per request):
    votes = {}
    for (h, t_clip) in hashes:
        for (songId, t_song) in local_index[h]:
            votes[(songId, t_song - t_clip)] += 1
    return top 3 (songId, Δ, score)
Recognizer: pick the best across shards
```
- **Correction from discussion:** a shard does **not** store `songId → list of hashes` (a forward index) for matching. Scanning ~1.5M songs × 20K hashes per query would be ~30B comparisons. It stores the **inverted index**, and the matching code runs **in the same process as the data** (compute next to data).
- The same hash key can exist **on several shards**, each holding entries for its own songs.

**Trade-offs**

| | **Option 1: by hash** | **Option 2: by songId** |
|---|---|---|
| Key lookups per query | **1,000 total** | 1,000 × N |
| Posting entries scanned | ~230K | **~230K (same!)** |
| Shards touched per query | ~all (random hashes) | all (broadcast) |
| Response size | **Raw postings ≈ 2 MB/query → ~10 GB/s** into Recognizers at 5K QPS | **Top 3 per shard → tiny** |
| Where voting happens | Recognizer (central) | Each shard (local), then a trivial max-merge |
| Partial aggregation on shards | ❌ Unsafe: the true song may get only 1–2 votes per shard, so shards can't prune | ✅ Exact: each shard sees all of its songs' votes |
| Hot keys (stop words) | ❌ One shard is hammered | ✅ Split evenly across shards |
| Writes (add / delete a song) | Touches all shards | **Local to one shard** |
| Works with off-the-shelf KV stores | ✅ Natural | Needs compute next to the data |

**Deciding factor:** total entries scanned are the same; Option 2 only adds **key lookups**.
- **Index on disk** (Cassandra-style): each lookup is a disk read → 1,000 × N is too slow → **Option 1**.
- **Index in memory**: a lookup is ~100 ns → 1,000 × 32 ≈ a few ms → **Option 2 wins** on network, hot keys, and simplicity.

*(Correction noted in discussion: "shards return partial (songId, Δ) counts to save network" only works for **Option 2**.)*

### 5.5 Which store fits which option?
Option 2 needs **compute next to the data** (each shard builds its own histogram). A plain KV store only returns data, so it naturally fits Option 1.

| Store | Natural fit | Pros | Cons |
|---|---|---|---|
| **Cassandra / ScyllaDB** (PK = hash, clustering = songId, t) | **Option 1** | Easy to explain, horizontal scale, good writes | On disk; 1,000 partition reads per query hurts tail latency. Option 2 needs key `(songBucket, hash)` → B disk reads per hash, too slow |
| **DynamoDB** (PK = hash, SK = songId#t) | **Option 1** | Fully managed | `BatchGetItem` caps at 100 keys → 10+ calls per query; costly at 5M reads/s |
| **Redis Cluster** (key = hash, value = packed postings) | **Option 1** (cluster shards by key) | In memory, fast, `MGET` + pipelining | 8 TB of RAM is expensive; Option 2 would need N independent instances + Lua / Redis Functions for voting (awkward) |
| **Elasticsearch / Lucene** (song = document, hashes = terms) | **Option 2** (shards by document) | Mature sharding, replication, segments | Offset-aligned voting needs a custom scoring script or plugin |
| **Custom in-memory index service** ✅ | **Option 2** (can do either) | Fastest; tiny responses; full control over pruning and early exit | You build and operate it |

**Why the custom option fits so well:** writes are rare (the hidden requirement), so you can:
1. **Build immutable index segments offline** (fingerprint → sort → compress → write files to blob storage).
2. Have shards **load or mmap** the segments into memory.
3. Put new songs into a small **delta segment** and **merge (compact)** periodically, like **Lucene** segments.
4. Get **lock-free reads**, trivial **replication** (copy files), and fast **recovery** (reload files).

**Sizing:** ~4–8 TB ÷ ~256 GB RAM per node ≈ **~32 shards × 3 replicas ≈ ~100 machines**.

### 5.6 Stop words and hot shards
- **In search engines:** words like "the" or "is" appear in nearly every document. Their posting lists are **huge** and **carry no information**, so engines drop or down-weight them.
- **In Shazam:** some `(f1, f2, Δt)` values occur in huge numbers of songs: common bass notes and chord intervals, standard drum patterns, **50/60 Hz electrical hum**, silence, and encoder artifacts. Their posting lists can hold **millions** of entries instead of ~230.
- **Why they hurt:** (1) **cost**: one lookup returns millions of entries; (2) **no information**: votes scatter across millions of songs and add noise; (3) **hot shard (Option 1)**: the key lives on **one shard**, nearly every query contains some common hashes, so that shard is overloaded while the others sit idle. With **Option 2** the list is split across all shards.
- **Fixes:** **stop-word removal** at index build (drop hashes with posting lists above a threshold), **IDF weighting** (`vote weight = log(N / list_length)`), or replicate hot keys (treats the symptom).

### 5.7 Raw audio
Stored at `songs/{songId}/master.flac` in an **infrequent-access / cold** storage class. It is read only to **re-fingerprint** the catalogue when `algo_version` changes.

> **Say this:** "Metadata is small, so **Postgres + cache**. Raw audio goes to **S3**. The hash index is an **inverted index** from hash to (songId, offset), about 8 TB. A v1 could be **Cassandra keyed by hash**. Since writes are rare, I'd build **immutable segments offline** and serve them from an **in-memory, document-partitioned** shard fleet. Each shard scores its own songs and returns only its top candidates, which keeps network traffic small, and new songs go into a **delta segment**."

---

## 6. Search optimization (the deciding section)

### 6.1 Framing: one formula, one lever per factor

```
Cost per query ≈  H  ×  L  ×  S
                  │     │     └─ shards / songs searched
                  │     └─────── posting list length per hash
                  └───────────── number of clip hashes looked up
```
At our scale: H ≈ 1,000, L ≈ 230, S = all shards → **~230K entries per query at 5K QPS**.

> **Open with:** "Every optimization shrinks one of these three factors, or stops work early."

### 6.2 Lever 1: search fewer songs (shrink S)

**1. Tiered index (hot tier).** *(This was your idea.)*
- **Result caching doesn't work**, because no two clips are identical (different noise, different start point). **Caching part of the index** does work: every query for a popular song searches the same small index.
- Top 1% of songs = 500K × 20K ≈ 10B entries ≈ **60–80 GB**, which fits **in RAM on every Recognizer node**, with no network hop.
- Search the hot tier first; **~90% of queries finish here**; on a miss, go to the full index.

| Problem | Fix |
|---|---|
| Misses pay twice in latency | **Hedge**: query both tiers in parallel and cancel the full search if the hot tier answers; or give the hot tier a short timeout |
| A false confident match (true song not in the hot tier; a similar popular song scores well) | **Stricter threshold + runner-up margin** in the hot tier; check the full index when the score is borderline |
| Popularity changes | **Rebuild hourly / daily** from query-log match counts; **preload** scheduled new releases |

**2. Region / language tiers.** A hot tier **per region** ("top songs in India this week"), routed by locale. A smaller set is faster and has fewer false collisions. Trade-off: travellers and global hits → **always fall back** to the global index.

**3. Recency / trending tier.** When a song airs on TV or radio, thousands of people Shazam it **within the same minute**. Check a tiny "matched in the last N minutes" set first. This is the closest thing to result caching that works.

### 6.3 Lever 2: fewer or cheaper hashes (shrink H and L)

**4. Stop-word removal + IDF weighting** (§5.6). Shrinks L a lot and fixes hot shards. Trade-off: over-pruning hurts noisy clips, so tune offline.

**5. Coarse-to-fine matching (candidate generation → verification).** The strongest single idea.

*Analogy:* finding a friend in a stadium. First, "look only at people in a red jacket" (cheap: 50,000 → 20). Then check those 20 faces carefully.

- **Stage 1, coarse (shortlist):** use only the **strongest ~200 hashes** (the loudest peaks, most likely to survive noise). Look them up and **count matches per song, ignoring Δ**. Keep the **top K ≈ 20** songs.
- **Stage 2, fine (verify):** for those 20 songs only, do full **offset (Δ) voting** with **all 1,000 hashes**.
- **Offset-guided verification:** stage 1 suggests *where* in the song the clip sits, so fetch only that song's hashes in the window **[Δ, Δ + clip length]** from a **forward index** (`songId → hashes by time bucket`) and compare locally.

| | Entries scanned |
|---|---|
| Normal: 1,000 × ~230 | ~230,000 |
| Coarse: 200 × ~230 + a small check on 20 songs | **~46,000 + small** |

- Trade-off: if the true song misses the top-K in stage 1, it is lost. **Keep K generous.**
- This is the same **retrieval → re-ranking** pattern used in search engines and recommenders.

### 6.4 Lever 3: stop early
**6. Early exit**
- **While streaming:** stop once the top bin clears the **threshold + runner-up margin** (§3.6).
- **Across tiers:** a confident hot-tier hit skips the full index.
- **Inside a shard:** stop scanning once the local best is already confident.

### 6.5 Lever 4: tail latency
**7. Tail-latency controls.** With fan-out to every shard, the **slowest shard sets the response time**.
- **Hedged requests:** if a replica is slow, send the same request to another and take whichever answers first.
- **Per-shard timeouts:** return the best result so far if it is already confident.
- **More replicas for hot data:** extra copies of the hot tier and popular shards.

### 6.6 Combined query flow

```
Clip hashes ─► Filter (drop stop words) ─► Hot tier (regional + trending, RAM)
                                              │ confident? ──► RETURN  (~90% stop here)
                                              ▼ miss
                                        Coarse pass on full index (top-K candidates)
                                              ▼
                                        Verify near offset Δ (forward index)
                                              ▼
                                        Threshold + margin ──► MATCH / NO MATCH
   (runs again on every streaming chunk, with early exit)
```

### 6.7 Summary of strategies

| # | Strategy | Shrinks | Main trade-off |
|---|---|---|---|
| 1 | **Tiered hot index** | S | Misses pay extra → hedge |
| 2 | **Region / language tiers** | S | Fallback for travellers and global hits |
| 3 | **Recency / trending tier** | S | Tiny; helps only burst traffic |
| 4 | **Stop-word removal + IDF** | L | Over-pruning hurts noisy clips |
| 5 | **Coarse-to-fine + offset-guided verification** | H × L | Top-K recall in stage 1 |
| 6 | **Early exit** (stream, tier, shard) | All | Threshold tuning: speed vs accuracy |
| 7 | **Hedging, timeouts, replicas** | Tail latency | Extra compute |

> **Say this (about 3 min):** "Query cost is roughly hashes × posting length × songs searched. First, **shrink the song set**: an in-memory **hot tier** per region, with fallback. Second, **shrink the posting lists**: drop **stop-word hashes** and weight the rest by **IDF**. Third, **coarse to fine**: the strongest few hundred hashes give ~20 candidates, which I verify near the predicted offset. Throughout, **exit early** once the top score clears a threshold with a margin, since the user is streaming. Finally, **hedged requests** keep the slowest shard from setting the latency."

---

## 7. Wrap-up: reliability, evolution, accuracy

### 7.1 Failure handling

| Component | Failure | What happens / fix |
|---|---|---|
| **Index shard node** | One replica dies | **Hedge** to another replica; replace the node by **reloading immutable segments** from blob storage (minutes, no rebuild) |
| **A whole shard** | All replicas down (rare) | **Degrade gracefully.** songId sharding: ~1/32 of songs missing, so return a confident match from the others or "try again". Hash sharding: ~1/N of lookups lost, and **voting still works** |
| **Recognizer** | Dies mid-stream | Stateless or short session; the client reconnects and re-records a few seconds |
| **Metadata DB** | Primary down | Fail over to a replica; the **cache** keeps serving popular songs |
| **Ingestion** | Job crash | Retry (**idempotent**); after N failures, mark `FAILED` |
| **Region** | Outage | **GeoDNS** to another region; hot tier everywhere, full index in a few large regions |

> **Key line:** "The matching algorithm already **tolerates missing hashes**, so partial failures reduce accuracy slightly instead of breaking the system."

### 7.2 Catalogue and algorithm evolution
- **Add songs:** write a **delta segment** → searchable in minutes → periodic **merge / compaction**.
- **Remove songs** (licensing takedowns): add the songId to a **tombstone list**, filter it at query time, and remove it physically at the next merge.
- **Algorithm change (v3 → v4), a blue-green re-index:**
  1. **Rebuild offline from raw audio**: 50M songs × ~2 s ÷ 1,000 workers ≈ **~1 day**.
  2. **Serve v3 and v4 side by side**, routing by `algo_version`.
  3. **Retire v3** once few users remain on old app versions.
  4. Costs **roughly 2× memory** during the migration.

### 7.3 Measuring accuracy
- **Offline test set:** catalogue clips **mixed with noise** (crowd, car, phone speaker) at different **SNR** levels, plus compression, plus **negative clips** (songs not in the catalogue).

| Metric | Meaning |
|---|---|
| **Precision** | When we answer, how often is it right? (**most important**) |
| **Recall** | When the song exists, how often do we find it? |
| **False-positive rate** | How often do negative clips wrongly match? |
| **Time to match** | Seconds of audio until early exit |

- **Tune:** fan-out, stop-word threshold, match threshold + margin, coarse-pass K.
- **Online signals:** **immediate retry rate** (a likely miss or wrong answer), a "wrong song" button, no-match rate, hot-tier hit rate, early-exit rate. **Shadow-test** new algorithms on live traffic.

### 7.4 Monitoring
p50 / p99 latency **per stage** (hot tier, coarse, verify), **per-shard load** (to catch hot shards), hot-tier hit rate, no-match rate, and **ingestion lag** (upload → LIVE).

### 7.5 Likely follow-ups

| Question | Answer |
|---|---|
| Live performance or remix? | Pitch and tempo changes alter f and Δt, so the classic method fails; needs **pitch/tempo-invariant hashes** (Panako-style) or ML. Out of scope |
| Humming? | **Query-by-humming** (melody matching) needs ML. Out of scope |
| Catalogue grows 10×? | Add document-partitioned shards; the hot tier keeps most queries the same cost |
| Viral spike on one song? | The **recency tier** catches it in seconds, the hot tier absorbs it, and Recognizers **autoscale** (they're stateless) |
| Offline mode? | Fingerprint on the device, **queue the hashes**, and query when back online (hashes are tiny) |
| Why not store hashes in SQL? | ~1T rows at 5M lookups/s is a KV / inverted-index workload; SQL adds overhead and gives nothing in return |
| How do you avoid wrong answers? | **Threshold + runner-up margin**, **IDF**, negative test clips; **precision over recall** |

---

## 8. Final choices to commit to in the interview

| Area | Final choice | One-line justification |
|---|---|---|
| **Fingerprinting** | Spectrogram → peaks → **pair hashes (f1, f2, Δt)**, fan-out ~5, short target zone | Noise-robust, time-invariant, no ML |
| **Where to fingerprint** | **On the client**, with **`algo_version`** | ~100× smaller payload, privacy, no server FFT |
| **Matching** | **Exact hash lookups + offset (Δ) voting + threshold + runner-up margin** | Small fraction of survivors is enough; precision over recall |
| **Query API** | MVP: one-shot `POST /recognize` → **streaming (gRPC / WebSocket)** with **early exit** | Faster answers; adaptive clip length |
| **Streaming state** | **In memory on the connection** (option C); **Redis + TTL** (option B) for flaky networks | Losing a session only costs a few seconds |
| **Hash index** | **Custom in-memory inverted index**, **document-partitioned by songId**, ~32 shards × 3 replicas | Tiny responses, no hot shards, local writes |
| **Index lifecycle** | **Immutable segments built offline** + **delta segment** + compaction (Lucene-style) | Writes are rare; lock-free reads; easy replication |
| **v1 fallback to mention** | **Cassandra keyed by hash** (term-partitioned) | Off-the-shelf; acceptable before scale requires custom |
| **Metadata** | **Postgres + JSONB** + read replicas + **Redis cache**; **CDN** for cover art | Small, relational, read-heavy; easy schema evolution |
| **Raw audio** | **S3, cold tier**, **presigned uploads** | Cheap; needed for re-indexing; binaries bypass app servers |
| **Ingestion** | **Jobs table + fingerprinter workers** (no Kafka) | One admin, few writes; idempotent with a duplicate check |
| **Search optimization** | **Stop words + IDF**, **regional hot tier + trending tier**, **coarse-to-fine**, **early exit**, **hedging** | Shrinks H × L × S |
| **Reliability** | Replicas, hedging, graceful degradation, **blue-green re-index**, tombstones | Matching tolerates missing hashes |

> **Closing line:** "It's a read-heavy search problem. Fingerprints come from the client, an in-memory document-partitioned inverted index answers with offset voting, and a hot tier plus coarse-to-fine matching keep most queries cheap. The write path stays deliberately simple because only one admin writes."
