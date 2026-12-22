# Privacy

This describes the service as the code runs it. The public demo runs on Google Cloud Run (asia-east1)
with its database on Neon (Singapore), operated by the repository owner. Anyone running their own copy
is the operator of the data below, with their own Notion, Anthropic and Langfuse accounts.

There are no accounts, no cookies and no analytics. The service keeps no record of who asked what.
The "Ask the radar" page is github-radar-ui's, and that site's own analytics are its to describe.

## Where a question goes

- **`POST /search`.** The query is embedded on the machine running the service and compared with the
  stored rows. It leaves the machine only inside a Langfuse trace (below), where the vector-store span
  records the query text; the public demo exports no traces.
- **`POST /ask`.** The question, together with the five archive rows retrieved for it, is sent to
  Anthropic's API to generate the answer, under the operator's API key and Anthropic's terms for it.
- **The page's bot check.** github-radar-ui's "Ask the radar" page loads Cloudflare Turnstile, which
  runs in the visitor's browser and collects the signals Cloudflare's own privacy policy describes. On
  the public demo this service sends Cloudflare only the token Turnstile issued, never the question or
  the visitor's address.
- **Langfuse, only when both Langfuse keys are set.** Each request is traced to Langfuse Cloud. A
  `/search` trace carries the query text; an `/ask` trace carries the question, the full prompt sent to
  Claude (the question and the retrieved rows), the answer, token counts and timings. Without both
  keys nothing is exported. **The public demo sets neither key**, so its visitors' questions and answers
  are not traced; the traces it exported until 2026-10-20 expire with the Langfuse plan's 30-day
  retention.
- **Microsoft, only outside the container image.** ONNX Runtime, which computes the embeddings, sends
  Microsoft usage telemetry by default in its official builds. The image, and so the public demo, turns
  it off with `ORT_DISABLE_TELEMETRY=1`; a copy run any other way (`mvn spring-boot:run`, the bare jar)
  sends it unless that variable is set. The public demo sent it until December 2026. ONNX Runtime is
  handed token ids, never the question's text.

## What it stores

| Where | Contents |
|---|---|
| Postgres (`vector_store`; Neon for the demo) | The Trending and Blog Archive rows synced from Notion, and their embeddings. Never questions or answers. |
| Application log | Startup, and Notion and Anthropic failures with the upstream error. Questions and answers are not logged. |
| Google Cloud Logging, demo only | Cloud Run's request log: method, path, status, latency, client IP address and user agent, kept for the log bucket's retention (30 days by default). Request bodies, and so questions, are not in it. |
| Process memory, prod profile only | For rate limiting: each recent client's IP address (an IPv6 client's /64, and its /48) with its request counters, at most 10,000 clients. Never logged or written anywhere, and gone on restart. |
| Langfuse, if enabled (not on the public demo) | The traces above, kept for the Langfuse plan's retention (30 days on the free plan). |

The trending rows are public GitHub repositories' names, descriptions and statistics, plus short
comments written by the upstream routines. The blog rows are public posts' titles and links, with a
brief and a comment written by the upstream routines; the table's author column is not read. Beyond
what those public pages already publish, such as a personal blog's address, they hold no personal
data. The Loot ledgers, which the UI shows only after a login, are not read at all.

## Removing it

Drop the `vector_store` table, or the database volume (`docker compose down -v`). Langfuse traces are
deleted from the Langfuse project, or expire with its retention.

## Questions

Open an issue at <https://github.com/zexion7873/radar-rag/issues>, or report a vulnerability privately as
described in [SECURITY.md](SECURITY.md).
