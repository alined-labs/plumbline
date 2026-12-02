<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="apps/web/public/brand/lockup-dark.svg">
    <img src="apps/web/public/brand/lockup.svg" alt="Plumbline" height="44">
  </picture>
</h1>

**Tenancy-law answers with verified citations, over Dubai, Spain, Colombia and Florida law.** Legal information, not legal advice.

Plumbline is a retrieval-augmented generation (RAG) system built evaluation-first. Hybrid retrieval runs inside Postgres over the official statutes; a verifier checks every quote an answer relies on against the retrieved text; and every model call is recorded, so the tests, CI and every published number replay from committed recordings, with no API keys and at no cost. The benchmark it is built against is 180 questions over the same statutes, in two source languages.

## What it does

- Answers tenancy questions in English, quoting each statute in its original language (Spanish for Spain and Colombia) with an English gloss.
- Checks every citation against the retrieved text, and drops the ones it cannot find.
- Declines when the indexed law does not answer the question, and answers in part when only part of it is covered.
- Answers for the law in force on a chosen date: editions, effective dates and struck-down provisions are data, not prose.
- Reads a lease and flags clauses that conflict with the statutes, each finding cited. The demo runs on ten invented leases; real uploads stay off until redaction has been red-teamed.

## Architecture

```mermaid
flowchart LR
  Q[question] --> R[hybrid retrieval<br/>dense + BM25, RRF in Postgres]
  R --> RR[local reranker]
  RR --> G[generation]
  G --> V[citation verifier<br/>and abstention]
  V --> S[streamed answer]
  GS[golden set] --> E[evaluation gate]
  V -.-> E
```

Details, contracts and ownership: [`docs/architecture.md`](docs/architecture.md). Decisions: [`docs/adr/`](docs/adr/README.md). The interface: [`DESIGN.md`](DESIGN.md).

## Quickstart

Needs Docker, [uv](https://docs.astral.sh/uv/), Node 22 and [pnpm](https://pnpm.io/) (pnpm can install Node itself: `pnpm runtime set node 22 -g`).

```bash
make setup        # git hooks, Python and JavaScript dependencies, Chromium for the e2e tests
make up           # Postgres (ParadeDB) and Redis
make api          # the API on :8000
make web          # the front end on :3000: with no key set, a stub answer streams end to end
make check        # everything the merge queue runs, in replay mode
```

`make help` lists every target.

## Repository

| Path | What |
| --- | --- |
| `apps/api/` | The API and the pipeline (Python 3.12, FastAPI, SQLAlchemy, Alembic) |
| `apps/web/` | The front end (Next.js, statically exported) on the Alined design system |
| `packages/rag-eval/` | The benchmark harness: golden-set schema, metrics, paired statistics |
| `packages/ts-client/` | Types generated from the OpenAPI schema, and the stream contract fixture |
| `packages/mcp-server/` | The corpus over MCP: search the law, read an article, check a clause |
| `data/` | The corpus manifest, the benchmark questions, ten invented leases with their expected findings |
| `evals/` | Evaluation configurations, the judge's calibration, results |
| `cache/` | Recorded model outputs, so evaluations replay at zero cost |

## What is in the repository

| Part | What it does | Where |
| --- | --- | --- |
| Ingestion | Fetches nine official sources pinned by sha256, parses them and splits them by article, with editions and effective dates as data | [`docs/ingestion.md`](docs/ingestion.md) |
| Retrieval | Dense and BM25 search fused with RRF in one SQL statement, filtered by jurisdiction and by the law in force on a date | [ADR-0001](docs/adr/0001-monorepo-and-postgres-only-hybrid-search.md) |
| Generation | Structured answers that quote the statute; a verifier that drops any citation it cannot find; abstention when the law does not answer | [`docs/architecture.md`](docs/architecture.md) |
| Judge | A binary judge on faithfulness and correctness, validated against labelled answers before any score of its is used | [`evals/calibration/`](evals/calibration/README.md) |
| Lease checker | Extracts clauses and checks each against the statutes, scored against expected findings | [`data/leases/`](data/leases/README.md) |
| Security | Prompt-injection tests on every path that reads untrusted text, redaction, per-tier quotas, spend caps and a kill switch | [`docs/security.md`](docs/security.md) |
| Harness | `rag-eval`: the benchmark schema, retrieval and answer metrics, paired statistics with confidence intervals | [`packages/rag-eval/`](packages/rag-eval/README.md) |
| MCP server | The corpus for any MCP client | [`packages/mcp-server/`](packages/mcp-server/README.md) |
| Operations | Production compose, backups with a restore test, the runbook, the cost model | [`docs/runbook.md`](docs/runbook.md) |

CI runs `make check` on every change: linting, strict typing on both sides, more than 1,200 Python tests at four levels, end-to-end tests with axe on desktop and phone, and a Lighthouse budget.

## What comes next

In order: the frozen `v1` benchmark with a verification record on every item; measured results with confidence intervals, each number linked to the committed file it comes from; a CI gate that fails on a regression; the live demo; then ablations, a failure analysis and a red-team report. Results appear here only once they are measured and reproducible.

## How it is built

[`AI_USAGE.md`](AI_USAGE.md) says what agents draft and what I decide and approve; [`docs/self-review.md`](docs/self-review.md) is the review protocol; [`AGENTS.md`](AGENTS.md) holds the rules every coding agent follows.

## Licence

Code: [Apache 2.0](LICENSE). Data: per source, in [`DATA_LICENSES.md`](DATA_LICENSES.md).
