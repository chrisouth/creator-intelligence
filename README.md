# Creator Intelligence

Turn any YouTube channel's long-form catalog into a queryable knowledge base: ingest, transcribe, embed, and query it semantically from Claude Desktop (or any MCP client).

Built with [n8n](https://n8n.io), the YouTube Data API, [Supadata](https://supadata.ai), OpenAI embeddings, and [Pinecone](https://www.pinecone.io). Tested against catalogs of 5,000+ videos.

> **This repo contains the framework and process only.** No ingested transcripts, no creator content, no credentials, and no live endpoints are included. You point it at whatever public channels you have the right to process, using your own API keys and your own storage.

## What it does

1. **Discover.** Pulls a channel's full upload history via the YouTube Data API, paginating through the entire catalog.
2. **Filter.** Checks each video's duration and skips anything under a configurable threshold (default: 3 minutes), so Shorts never enter the pipeline.
3. **Deduplicate.** Cross-references a ledger before doing any expensive work, so re-running never reprocesses a video.
4. **Transcribe.** Pulls transcripts via the Supadata API.
5. **Embed.** Generates OpenAI embeddings and upserts them into a Pinecone index, namespaced per channel.
6. **Serve.** Exposes one MCP tool, `search_creator_content(creator, query)`, so any MCP-aware client can query the corpus.

## Architecture

```mermaid
flowchart TD
    A["Orchestrator workflow<br/>(scheduled or manual)"] -->|"executes per active channel"| W["Worker workflow"]

    subgraph Worker ["Worker: one batch, one channel, per run"]
        W --> W1["Read cursor"]
        W1 --> W2["Fetch uploads page<br/>(YouTube Data API)"]
        W2 --> W3["Dedup vs ledger"]
        W3 --> W4["Duration filter<br/>(long-form only)"]
        W4 --> W5["Transcribe<br/>(Supadata)"]
        W5 --> W6["Embed and upsert<br/>(OpenAI + Pinecone)"]
        W6 --> W7["Record in ledger<br/>+ advance cursor"]
    end

    CS[("Cursor store")] <--> W1
    W7 --> CS
    L[("Ledger<br/>dedup + audit")] <--> W3
    W7 --> L

    W6 --> P[("Pinecone index<br/>namespace per channel")]
    P --> Q["MCP query server<br/>search_creator_content(creator, query)"]
    Q --> C["Claude Desktop / any MCP client"]
```

A static version of this diagram lives at [`docs/architecture.svg`](docs/architecture.svg).

## Why it's built this way

- **Cursor-based sweeping.** A channel with thousands of videos can't be processed in one run without hitting memory or rate limits. The pipeline stores a pagination cursor per channel and advances it a fixed batch (~1,000 videos) per run, so a full catalog sweep is just "run it repeatedly until the count stops changing."
- **Ledger-first dedup.** Every video is checked against a ledger *before* any transcription or embedding work happens, and the ledger write is an upsert keyed on video ID. There is no path to a duplicate record, even across retries or overlapping runs.
- **One MCP tool for all creators.** Rather than one MCP server per channel, a single tool takes a `creator` argument and resolves the matching Pinecone namespace. Adding a channel is a data operation, not new infrastructure.

See [`docs/workflows.md`](docs/workflows.md) for the node-by-node logic and the rationale behind less obvious choices (why duration checks run per-item, why the ledger write is an upsert, and so on).

## Stack

| Component | Role | Notes |
|---|---|---|
| n8n | Orchestration | Self-hosted or n8n Cloud |
| YouTube Data API v3 | Catalog, metadata, duration | Free-tier quota applies |
| Supadata API | Transcript retrieval | Paid tiers scale credits/month |
| OpenAI embeddings | Vectorization | `text-embedding-3-small` (1536 dims) in the reference build |
| Pinecone | Vector storage | One index, namespace per channel |
| Airtable (or any DB) | Ledger + channel registry | Swap for Postgres/SQLite beyond free-tier row caps |
| MCP | Query interface | Claude Desktop or any MCP-compatible client |

## Setup

1. **Environment.** Copy `.env.example` to `.env` and fill in your own values. Nothing in this repo contains a real credential.
2. **Import workflows.** Import the four files in [`workflows/`](workflows/) into your n8n instance: Ingest (orchestrator), Ingest-Worker, Query-Engine, and Query (MCP server). Every node that needs a real value carries an inline note marking its placeholder, chiefly:
   - Your ledger and channel-registry base/table IDs (Airtable in the reference build; swap the nodes for Postgres or any DB)
   - Your n8n Data Table ID for the cursor store
   - Your Pinecone index name
   - The cross-workflow `workflowId` references: after import, point WF-Creator-Ingest at the Worker's actual ID and WF-Creator-Query at the Query-Engine's actual ID
3. **Credentials.** Wire up YouTube Data API, your transcript provider, OpenAI, Pinecone, and your ledger store in n8n.
4. **Seed data.** Add a row per channel to your registry (channel ID, display name, status "Active") and a matching row in the cursor table (creator, empty cursor). Seeding the cursor row is required; the Worker halts if no cursor row exists.
5. **Ingest.** Run the orchestrator. For large channels, re-run it until a run adds zero new long-form videos; each run advances the cursor by one batch.
6. **Query.** Activate `WF-Creator-Query` and point your MCP client at its endpoint. **Set real authentication and a non-guessable path on this endpoint before using it beyond local experimentation.** An open MCP endpoint pointed at your vector store and API spend is a real exposure if the URL leaks.

## Responsible use

This tool processes publicly available YouTube content via YouTube's own Data API. You are responsible for:

- Complying with YouTube's Terms of Service for whatever you point it at.
- Respecting creators' rights. This is intended for personal research and learning, not for republishing or commercializing others' content.
- Your own API costs and rate limits across YouTube, Supadata, OpenAI, and Pinecone.

## License

MIT. See [`LICENSE`](LICENSE). Use at your own discretion and risk.
