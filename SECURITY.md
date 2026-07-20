# Security

This is a reference implementation for personal use, not a hosted service. There is no live endpoint, no credentials, and no ingested content in this repository. Security here is about how **you** deploy it.

## Before you deploy

**1. Lock down the MCP endpoint.** The MCP Server Trigger in `WF-Creator-Query.json` ships with authentication set to `none` and a placeholder path. Before activating it:

- Set the path to a long, random, non-guessable string (a UUID works). The path is part of your public URL; a guessable path on a guessable hostname is an open door.
- Enable bearer token or header authentication on the trigger if your MCP client supports it. An unauthenticated endpoint pointed at your vector store and API keys means anyone with the URL can run queries on your OpenAI and Pinecone spend.
- Never post the endpoint URL anywhere, including screenshots.

**2. Keep credentials out of git.** All keys belong in n8n's credential store or your local `.env` (which `.gitignore` excludes). Never hardcode a key into a workflow node.

**3. Be careful re-exporting workflows.** If you export workflows from your own n8n instance back into this repo, the export will contain your real base IDs, table IDs, workflow IDs, and credential references. Scrub them to placeholders before committing. A quick check before any commit:

```bash
grep -rInE '\b(app|tbl|pat)[A-Za-z0-9]{14,}' workflows/
```

Any match is a real Airtable identifier that should not be published.

**4. Cap your spend.** The Worker's per-run limits (`maxRequests` on pagination, the Cap Per Run node) are your budget controls across YouTube quota, transcript credits, embeddings, and Pinecone writes. Keep them in place until you have a feel for per-run cost.

## Reporting a vulnerability

If you find a security issue in the workflows or documentation, please use GitHub's private vulnerability reporting on this repository ("Security" tab, "Report a vulnerability") if available, or open an issue. This is a personal project maintained on a best-effort basis, but security reports get priority.
