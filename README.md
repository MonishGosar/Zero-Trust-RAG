# Folio / Zero-Trust RAG

Ask questions about documents your account can access. Folio returns answers with citations, source excerpts, and a trace of the access decision.

**Status:** local reference application with a preview Python SDK. Built with Next.js, FastAPI, SQLite, Qdrant, and Azure OpenAI.

[Quick start](#quick-start) · [Architecture](#architecture) · [Permissions](#how-permissions-work) · [Python SDK](#python-sdk-preview) · [Benchmarks](#benchmarks) · [Documentation](#documentation)

## What you can do

- Upload PDF, DOCX, Markdown, or text files and assign document access.
- Ask questions, inspect cited passages, and request charts or tables from retrieved data.
- See the **Trust summary** and **Access Map** beside the answer.
- Call the API from your own application through the preview Python client.

## Quick start

**You need:** Git, Python 3.11–3.13, [uv](https://docs.astral.sh/uv/getting-started/installation/), Node.js 20.9+, npm, and Azure OpenAI chat and embedding deployments.

Docker is optional. The default vector store is embedded Qdrant on your machine.

### 1. Clone and install the backend

```sh
git clone https://github.com/MonishGosar/Zero-Trust-RAG.git
cd Zero-Trust-RAG
uv sync --locked
```

### 2. Configure Azure OpenAI

For a fresh checkout, copy the example configuration:

```sh
cp .env.example .env
```

In PowerShell, use `Copy-Item .env.example .env`. Keep your existing `.env` if you have already configured it.

Fill in these four values in the root `.env` file:

```dotenv
AZURE_OPENAI_ENDPOINT=https://YOUR-RESOURCE.openai.azure.com
AZURE_OPENAI_API_KEY=YOUR_KEY
AZURE_OPENAI_CHAT_DEPLOYMENT=YOUR_CHAT_DEPLOYMENT
AZURE_OPENAI_EMBEDDING_DEPLOYMENT=YOUR_EMBEDDING_DEPLOYMENT
```

Use your Azure **deployment names**. Keep the key in your local `.env`; the file is ignored by Git. Leave `AZURE_OPENAI_API_VERSION` empty for the v1 API, or set it if your deployment requires the older Azure deployment API.

Check both deployments before starting the app. This makes small live Azure requests:

```sh
uv run python -m scripts.check_azure
```

Expected output: an embedding dimension count and `Chat deployment connected.`

### 3. Start the API in terminal 1

From the repository root:

```sh
uv run uvicorn backend.main:app --host 127.0.0.1 --port 8000
```

Check [API health](http://127.0.0.1:8000/health) or open the [API reference](http://127.0.0.1:8000/docs). Health should report `azure_configured: true` and `vector_store: ready`.

Run one API process when using embedded Qdrant, which locks its storage directory.

### 4. Start the frontend in terminal 2

Open a second terminal in the same repository:

```sh
cd frontend
npm ci
npm run dev -- --port 3001
```

If PowerShell blocks the npm script, use `npm.cmd` instead of `npm`.

Open **[http://127.0.0.1:3001](http://127.0.0.1:3001)**. The frontend forwards `/api` requests to the local API on port 8000.

### 5. Upload a document and ask a question

1. Complete first-run setup to create your local administrator account.
2. Upload [`examples/quarterly-report.md`](examples/quarterly-report.md), a fictional report.
3. Wait for the document to show **Ready**.
4. Ask **“What was APAC revenue?”** The report contains **$82M**.
5. Open the cited passage and the **Trust summary** to inspect the evidence and access decision.

![Access Map beside a cited answer](docs/screenshots/access-map.png)

## Architecture

Folio has two paths: indexing a document and answering a question.

```mermaid
flowchart TD
    Upload["Administrator uploads a file and access policy"] --> Parse["Parse and split into chunks"]
    Parse --> Embed["Azure OpenAI embeddings"]
    Embed --> Vectors["Qdrant: vectors and inherited access fields"]
    Upload --> Catalog["SQLite: users, sessions, document policies, and audits"]
    Question["Next.js interface or Python SDK"] --> API["FastAPI: verify session, tenant, and current roles"]
    Catalog --> API
    API --> Search["Search only authorized, ready documents"]
    Vectors --> Search
    Search --> Audit["Recheck access and record retrieval audit"]
    Audit -->|Authorized passages| Model["Azure OpenAI answer generation"]
    Model --> Recheck["Validate citations and recheck access before release"]
    Recheck --> Answer["Cited answer and access trace"]
```

**When you upload:** the API validates the file and access policy, saves metadata in SQLite, and queues parsing. Chunks inherit the document policy. Azure creates embeddings, and Qdrant stores vectors with the inherited access fields.

**When you ask:** the API verifies your current identity, filters retrieval by tenant and document access, and records an audit event. Only authorized passages enter answer generation. Access is rechecked during the request and before release; detected revocations suppress the result. Empty authorized context skips answer generation.

| Component | Responsibility |
| --- | --- |
| Next.js + assistant-ui | Document workspace, questions, citations, and access trace. |
| FastAPI | Authentication, document access, ingestion, retrieval, and answers. |
| SQLite | Accounts, revocable sessions, document metadata, chunk previews, and audits. |
| Qdrant | Vector search with tenant and document access filters. |
| Azure OpenAI | Embeddings and answer generation. |
| Native parsers + Docling | Text extraction and document structure. |

Local storage lives under `.data/`: uploads, `catalog.sqlite`, and embedded Qdrant. See [the detailed architecture](ARCHITECTURE.md) for the code map, request gates, and security boundaries.

## How permissions work

A document is readable when:

```text
same tenant AND (document owner OR allowed role OR explicitly allowed user)
```

The API and Qdrant enforce access. The language model does not decide permissions. Missing access metadata denies access, and the administrator role alone does not grant access to every document.

Checks cover document routes, retrieval, and answer release. A change after the final access check can still race with delivery; context already sent while authorized cannot be recalled.

Citation validation checks that references exist. It does not prove that every statement is supported. The optional [financial evidence check](docs/CONFIGURATION.md#optional-financial-evidence-check) checks literal amounts and percentages; a matching value attributed to the wrong company or period can still pass.

Managed SSO, SharePoint/Entra identity mapping, and source permission synchronization remain planned. The current app uses local accounts and document policies.

## Python SDK preview

From the repository root, install the client into your application's environment:

```sh
pip install ./sdk/python
```

`folio-client` provides asynchronous login, retrieval, answers, and streaming. Use a separate Folio session for each end user; the API remains responsible for authorization.

See [SDK examples and the session contract](sdk/python/README.md). The SDK is a repository preview, not a published PyPI release or managed identity integration.

## Benchmarks

| Evaluation | Recorded result | What it measures |
| --- | --- | --- |
| Permission regression suite | 40/60 → 60/60 cases pass | Real API/auth/storage with a deterministic provider and forced revocation interleavings. |
| SciFact retrieval | Azure dense nDCG@10: 0.7292; BM25: 0.6617 | Ranking on 5,183 documents and 300 queries in an entirely authorized corpus. |
| Live Azure answer smoke test | `gpt-6-luna`: 20/20 value and citation checks | 20 authored questions on one fictional document. Original literal matching: 16/20. |
| Financial literal check | Unsupported-value acceptance: 7 → 0 | 13 authored cases; all 6 supported examples remain allowed. |

These evaluations have different scopes. They do not establish production security, full ingestion quality, semantic claim support, or superiority over competing products. See [methodology, raw reports, and scoring limits](benchmarks/README.md).

Run the permission gate from the repository root without Azure credentials:

```sh
uv run python -m scripts.benchmark_permissions --output benchmark-output/permissions.json --gate
```

## Development checks

Backend, from the repository root:

```sh
uv run pytest -q
uv run ruff check backend tests scripts
```

Frontend, in a separate terminal:

```sh
cd frontend
npm ci
npm run typecheck
npm run build -- --webpack
npm run test:e2e
```

Browser tests use isolated storage and a deterministic Azure test provider. They do not exercise live Azure.

## Documentation

| Guide | Read it for… |
| --- | --- |
| [Architecture](ARCHITECTURE.md) | Access policy, data flow, code layout, and security limits. |
| [Configuration and troubleshooting](docs/CONFIGURATION.md) | Azure options, external Qdrant, parser settings, and financial evidence checks. |
| [Python SDK](sdk/python/README.md) | Integration examples, per-user sessions, and streaming. |
| [Benchmarks](benchmarks/README.md) | Reproduction commands, raw results, and evaluation limits. |
| [Roadmap](docs/ROADMAP.md) | Source connectors, permission freshness, claim support, and production infrastructure. |

This app is intended for local evaluation. Public deployment needs managed provisioning, HTTPS, operational controls, and an independent security review; see [deployment boundaries](ARCHITECTURE.md#current-storage-and-scope).
