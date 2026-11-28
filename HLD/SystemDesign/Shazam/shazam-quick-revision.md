# Shazam HLD: Quick Revision

**Core idea:** a read-heavy search problem. Client fingerprints → in-memory inverted index → offset voting. **One admin writes → keep ingestion simple.**

## Must-ask first
Catalogue (~50M) · clip length (5–10 s) · noise (yes) · QPS (~5K peak) · **who uploads? (one admin)** · latency (<3 s) · no ML

## Key numbers
~20K hashes/song · **~1T entries · ~8 TB index** · ~230 entries per hash key · **~5M lookups/s** (5K QPS × 1K hashes) · 250 TB raw audio · 50 GB metadata

## Key decisions and why

| # | Decision | Why |
|---|---|---|
| 1 | **Spectrogram → peaks → pair hashes (f1, f2, Δt)** | Peaks survive noise; pairs are specific; Δt is relative, so start point doesn't matter |
| 2 | **Fan-out ~5, short target zone (<1–2 s)** | Trades index size against noise robustness; both peaks must fit in the clip |
| 3 | **Exact lookups, no nearest-neighbour** | O(1); robustness comes from quantization + redundancy |
| 4 | **Offset voting on (songId, Δ) + threshold + runner-up margin** | Matches must line up in time; count-only favours long songs; precision > recall |
| 5 | **Fingerprint on the client + `algo_version`** | ~8 KB vs ~800 KB, privacy, no server FFT |
| 6 | **Streaming with early exit** (MVP: one POST) | Answers as soon as confident; clip length adapts |
| 7 | **Votes in memory on the connection** (Redis + TTL fallback) | Losing a session costs only a few seconds |
| 8 | **Inverted index `hash → [(songId, t)]`** | Time is needed for Δ; duplicate hashes across songs are expected |
| 9 | **Shard by songId (document-partitioned), in memory** | Shards vote locally and return top 3 → tiny responses, no hot shards, local writes |
| 10 | **Custom in-memory index, immutable segments + delta** (v1: Cassandra by hash) | Writes are rare → build offline, lock-free reads, easy replication |
| 11 | **Postgres + JSONB + Redis cache, CDN for art** | Small, relational, read-heavy; instant `ADD COLUMN`; JSONB for flexible fields |
| 12 | **S3 cold tier + presigned uploads** | Binaries bypass app servers; raw audio kept for re-indexing |
| 13 | **Jobs table + workers, no Kafka** | One admin; idempotent; duplicate check before indexing |

## Hash vs songId sharding (one line each)
- **By hash:** 1K lookups total, but ~2 MB of raw postings per query, hot shards, central voting → fits **disk-based KV**.
- **By songId:** 1K × N lookups (cheap in RAM), same entries scanned, local voting → **top 3 per shard** → fits **in-memory**. ✅

## Search optimization: `cost ≈ H × L × S`
1. **Hot tier** (top 1% in RAM, regional) → ~90% of queries stop here *(S)*
2. **Recency / trending tier** for TV and radio spikes *(S)*
3. **Stop-word removal + IDF** → kills huge, useless posting lists and hot shards *(L)*
4. **Coarse-to-fine:** 200 strongest hashes → top 20 (count-only) → verify near Δ *(H × L)*
5. **Early exit:** stream, tier, shard
6. **Hedging + timeouts:** the slowest shard sets latency

## Reliability one-liners
Replicas + hedging · **voting tolerates missing hashes** · **blue-green re-index** from raw audio on `algo_version` change · **tombstones** for takedowns · measure **precision / recall / false positives** on noisy and negative clips

## Pitfalls
❌ Over-engineering ingestion without asking who writes · ✅ when stuck, **narrow the search space** · ⏱️ cut algorithm depth, not optimization
