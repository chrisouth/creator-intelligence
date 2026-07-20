# Workflow Reference

Four n8n workflows make up the pipeline. This document describes each one's nodes
and logic in enough detail to rebuild them from scratch, or to guide reconstructing
them from your own exported JSON.

---

## 1. Orchestrator

**Trigger:** Schedule (e.g. weekly) or manual.

**Logic:**
1. Read the list of active channels from your channel registry (ledger DB /
   Airtable / Postgres — whatever you're using), filtered to "active" status.
2. For each active channel, execute the Worker workflow (sub-workflow call, mode:
   "once per item" / "for each"), passing the channel's ID and display name.

That's the entire orchestrator — it fans out to the Worker per channel and lets
each Worker run handle its own pagination state independently.

---

## 2. Worker

This is where the real logic lives. One run processes **one batch** (default
~1,000 videos) for **one channel**, then stops — advancing the channel's cursor
so the next run picks up where this one left off.

**Input:** channel ID, display name (from Orchestrator).

**Steps:**
1. **Get ledger entries for this channel** — query your ledger for all already-
   ingested video IDs belonging to this channel. Used later for dedup.
2. **Resolve uploads playlist** — call YouTube Data API `channels.list` with
   `part=contentDetails` to get the channel's uploads playlist ID.
3. **Read cursor** — look up this channel's stored pagination cursor (empty
   string on first run).
4. **Fetch a page of videos** — call YouTube Data API `playlistItems.list` with
   `part=snippet`, the uploads playlist ID, `maxResults=50`, and `pageToken` set
   to the stored cursor. Paginate automatically up to a batch cap (e.g. 20 pages
   = ~1,000 videos) — this cap is what keeps each run memory-safe on very large
   channels.
5. **Deduplicate within the batch** — some catalogs return overlapping items
   across pages; dedupe on video ID within this run's result set.
6. **Filter unprocessed** — drop any video ID already present in the ledger
   entries pulled in step 1. This is the primary dedup gate — nothing expensive
   happens to a video already ingested.
7. **Check duration** — call YouTube Data API `videos.list` with
   `part=contentDetails` **per video** (not batched) to get exact duration. This
   was a deliberate choice: n8n's batch-mode HTTP requests break the 1:1 item
   lineage that later nodes depend on (`pairedItem` tracking), so per-item calls
   with a small concurrency cap (e.g. 15 requests / 150ms) are used instead.
8. **Parse duration → seconds**, and **filter to long-form** (duration above your
   threshold, default 180s). This is what excludes Shorts from the corpus.
9. **Cap per run** (e.g. 100 videos) as a safety limit on API/credit spend per run,
   independent of the pagination batch cap above.
10. **Fetch transcript** (Supadata API), batched modestly (e.g. 5 requests / 500ms).
11. **Drop empty transcripts** — some videos have no captions (music, pure
    visuals/gameplay, etc.) and can never be transcribed; these are silently
    skipped each run rather than causing an error.
12. **Format** — build a clean text document per video: creator name, title, video
    URL, published date, and the transcript body.
13. **Embed and upsert to Pinecone** — generate the embedding and upsert into your
    Pinecone index under a namespace derived from the channel's slug.
14. **Record in ledger** — **upsert** (not insert) keyed on video ID. This is the
    core integrity guarantee: even if a run is retried, re-triggered, or overlaps
    with a previous partial run, no duplicate ledger rows or duplicate Pinecone
    vectors can result.
15. **Extract next cursor** — from the *last* page fetched in step 4, pull the
    `nextPageToken`.
16. **Save cursor** — upsert the channel's cursor row with the new token. The next
    Worker run for this channel will resume exactly here.

**Optional archive step:** the reference build also saved each formatted
transcript as a `.txt` file to cloud storage (OneDrive) as a raw backup. This is
non-essential — if your storage quota fills up, or you don't want the archive,
disable this node; nothing downstream depends on it.

**Note on scale:** on a channel with several thousand videos, this Worker is run
repeatedly (once per ~1,000-video batch) until a run adds zero new long-form
videos and the cursor loops back to the start — that's the signal the full
catalog has been swept.

---

## 3. Query Engine (RAG)

**Trigger:** called by the MCP Query workflow (sub-workflow).

**Logic:**
1. Take `creator` and `query` as input.
2. Load the Pinecone index, scoped to the namespace matching `creator`.
3. Run a similarity search (e.g. top 6 matches) against the query.
4. Return the matched passages with their source video metadata (title, URL).

---

## 4. MCP Query Server

**Trigger:** MCP Server Trigger node (exposes an HTTP/SSE endpoint implementing
the MCP protocol).

**Tool exposed:** `search_creator_content(creator, query)` — calls the Query
Engine sub-workflow and returns its result as the tool's output.

**Auth:** the reference build used no authentication on this endpoint (personal,
low-stakes use). **If you deploy this yourself, put real authentication in front
of it** — an unauthenticated MCP endpoint pointed at your own Pinecone index and
API spend is not something to leave open on a public URL.

---

## Data stores

You need three simple pieces of state, in whatever DB you prefer (Airtable,
Postgres, SQLite, etc.):

1. **Channel registry** — one row per channel: channel ID, display name, active
   flag.
2. **Ledger** — one row per ingested video: video ID (unique/upsert key), creator,
   title, ingested timestamp. This is both the dedup gate and an audit trail.
3. **Cursor store** — one row per channel: channel identifier, current pagination
   cursor (pageToken string, empty = start of catalog).

Free-tier tools (like Airtable's free plan) often cap total rows per base — worth
checking that cap against how many videos you expect to ingest, and planning a
migration to a proper database if you'll exceed it.
