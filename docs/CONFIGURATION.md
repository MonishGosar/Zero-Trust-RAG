# Configuration and troubleshooting

[Back to the quick start](../README.md#quick-start)

The API loads settings from the repository-root `.env`. Copy [`.env.example`](../.env.example) for a new installation, fill in your local values, and restart the API after changes.

## Azure OpenAI

| Setting | Purpose |
| --- | --- |
| `AZURE_OPENAI_ENDPOINT` | HTTPS Azure resource URL or complete `/openai/v1/` base URL when using the v1 API. |
| `AZURE_OPENAI_API_KEY` | Key for that resource. Keep it out of source control. |
| `AZURE_OPENAI_CHAT_DEPLOYMENT` | Chat deployment name from your resource. |
| `AZURE_OPENAI_EMBEDDING_DEPLOYMENT` | Embedding deployment name from your resource. |
| `AZURE_OPENAI_API_VERSION` | Leave empty for the v1 API. Set an API version for the older Azure deployment API, using a resource-root endpoint. |
| `AZURE_OPENAI_EMBEDDING_ENDPOINT` | Optional separate embedding resource. Otherwise the main resource is used. |
| `AZURE_OPENAI_EMBEDDING_API_KEY` | Optional key for the separate embedding resource. Otherwise the main key is used. |

Use `uv run python -m scripts.check_azure` from the repository root to test both deployments with synthetic input. It makes live API requests and prints connection status without printing keys. An Azure deployment name may differ from the underlying model name.

## Vector storage

Leave `QDRANT_URL` empty to use embedded Qdrant under `.data/qdrant`. Run one API process because embedded Qdrant locks its directory.

For the optional local Qdrant server, run from the repository root:

```sh
docker compose up -d qdrant
```

Then set `QDRANT_URL=http://127.0.0.1:6333` in `.env` and restart the API. The Compose service binds to loopback and uses a Docker volume. `QDRANT_API_KEY` is optional for a server that requires it. Changing the URL selects a different store; it does not migrate existing vectors.

`QDRANT_COLLECTION` defaults to `documents_v1`. `DATA_DIR` selects the directory for local uploads and SQLite metadata; its default is `.data` in the repository root. Azure receives text for embeddings and authorized passages for answer generation.

## Retrieval and parsing

| Setting | Default | Purpose |
| --- | --- | --- |
| `MAX_UPLOAD_MB` | `20` | Maximum accepted file size. |
| `RETRIEVAL_TOP_K` | `5` | Maximum number of retrieved passages. |
| `RETRIEVAL_SCORE_THRESHOLD` | `0.25` | Minimum vector similarity score. |
| `PDF_PARSING_MODE` | `auto` | Uses native text for simple PDFs; `docling` forces structure reconstruction. |
| `EMBEDDING_BATCH_SIZE` | `32` | Maximum chunks per embedding request. |
| `EMBEDDING_BATCH_MAX_TOKENS` | `24000` | Maximum token budget per embedding batch. |

Start with the Markdown example to check the complete path without PDF conversion. Docling-backed parsing may need model assets on first use. Ingestion uses bounded in-process workers; it is not a durable job queue. Interrupted uploads must be submitted again.

## Optional financial evidence check

Set this in `.env` and restart the API:

```dotenv
FINANCIAL_EVIDENCE_CHECKS=true
```

The check compares literal money and percentage values in answer text with passages cited after each claim span. It recognizes equivalent formats such as `$82M`, `$82 million`, and `$82,000,000`, including signs and scales. Unsupported values or an uncited financial tail withhold the answer and generated UI.

The API returns `evidence_checks` with scope and a status of `passed`, `failed`, or `not_checked`. `not_checked` does not mean that a claim passed verification.

The check is conservative. It does not semantically verify entity/period attribution, derived amounts, spelled-out numbers, values whose units exist only in table headers, non-numeric prose, or chart/table UI values. A supported number assigned to the wrong company or period can pass. Valid references and matching values do not prove every claim is true.

The [13-case report](../benchmarks/results/financial-evidence.json) records unsupported-value acceptance falling from 7 to 0 while preserving all 6 supported cases. These are authored consistency cases. See [benchmark limits](../benchmarks/README.md#next-experiments).

## Sessions and frontend connection

`AUTH_JWT_SECRET` optionally provides a stable signing secret of at least 32 characters. Leaving it empty creates an in-memory key at startup, so restarting the API requires a new sign-in. Sessions are also checked server-side and can be revoked.

Use `AUTH_COOKIE_SECURE=false` for local HTTP. Public deployment requires HTTPS and secure cookies, along with the other controls in [the architecture guide](../ARCHITECTURE.md#current-storage-and-scope).

The Next.js server forwards `/api` to `http://127.0.0.1:8000` by default. Set `API_URL` in the frontend process environment before starting it if the backend is elsewhere. For non-default browser origins, configure `AUTH_ALLOWED_ORIGINS` as a JSON array, as shown in `.env.example`.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| `azure_configured` is false | Fill in all four required settings in the root `.env`, then restart the API. |
| Connection check fails | Verify deployment names, endpoint/API-version pairing, and the key's Azure resource. |
| Qdrant directory is locked | Stop the extra API process or use the optional Qdrant server. |
| Upload stays in a failed state | Inspect its error. Resolve parser/Azure settings and upload again. |
| No supporting passages | Confirm the document is Ready and shared with the signed-in account, then inspect retrieval settings. |
| Session disappears after restart | Sign in again, or configure a stable `AUTH_JWT_SECRET` for local use. |
| Frontend cannot reach the API | Keep both terminals running and check `/health` on port 8000. |
| PowerShell blocks npm | Use `npm.cmd` for the frontend commands. |
