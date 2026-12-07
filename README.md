<div align="center">

<img src="docs/assets/logo.svg" alt="LangGraph Orchestrator logo" width="120">

# LangGraph Multi-Agent Orchestrator

**Agents that plan, check their own work and retry, on open-source LangGraph.**

A planner → tool → critic loop and a retrieve → answer → judge RAG pipeline, built as LangGraph `StateGraph`s with conditional retry edges.<br />
Served by FastAPI on a Hugging Face Space behind a Cloudflare Worker, with a real DeepSeek judge, at $0 fixed cost.

[![CI](https://img.shields.io/github/actions/workflow/status/VMG-Emjan/ai-langgraph-orchestrator/ci.yml?branch=main&label=CI&style=flat-square)](https://github.com/VMG-Emjan/ai-langgraph-orchestrator/actions/workflows/ci.yml)
[![Python 3.11 | 3.12](https://img.shields.io/badge/Python-3.11%20%7C%203.12-3776ab?style=flat-square&logo=python&logoColor=white)](.github/workflows/ci.yml)
[![LangGraph 1.2.7](https://img.shields.io/badge/LangGraph-1.2.7-1c3c3c?style=flat-square)](requirements.txt)
[![FastAPI 0.128](https://img.shields.io/badge/FastAPI-0.128-009688?style=flat-square&logo=fastapi&logoColor=white)](requirements.txt)
[![Tests](https://img.shields.io/badge/tests-18%20passing-2ea44f?style=flat-square)](docs/running.md#tests-no-api-key-required)
[![License: MIT](https://img.shields.io/badge/license-MIT-f4c430?style=flat-square)](LICENSE)

<a href="#get-started"><img alt="Get started" src="https://img.shields.io/badge/Get%20started-4493F8?style=for-the-badge" height="40"></a> <a href="https://langgraph-rag-proxy.auratum.workers.dev/docs"><img alt="Live demo" src="https://img.shields.io/badge/Live%20demo-2ea44f?style=for-the-badge" height="40"></a> <a href="docs/architecture.md"><img alt="Architecture" src="https://img.shields.io/badge/Architecture-24292f?style=for-the-badge" height="40"></a> <a href="docs/deployment.md"><img alt="Deployment" src="https://img.shields.io/badge/Deployment-24292f?style=for-the-badge" height="40"></a>

<br />

<img src="docs/assets/hero.svg" alt="A client calls /ask or /orchestrate through a Cloudflare Worker. FastAPI runs two LangGraph StateGraphs (planner, tool, critic and retrieve, answer, judge) with conditional retry edges, calling DeepSeek and a local Chroma store. Results: a judged, cited answer, a node trace in SQLite, and $0 fixed hosting." width="1000" />

<sub>One request, two agent graphs, and nothing returns until the critic or judge approves it.</sub>

</div>

## What the orchestrator does

Wiring agents together with plain function calls or a workflow tool breaks down once you need cycles,
conditional branching and durable state. This repo is a minimal, runnable reference for **formal LangGraph
orchestration**: one typed state object, `add_conditional_edges` for retry loops, and a `MemorySaver`
checkpointer that keeps each run resumable and inspectable.

The planner, critic and judge are real LLM agents (DeepSeek, OpenAI-compatible); the tool step is
deterministic, so runs are reproducible and CI needs no API key. [Why LangGraph →](docs/architecture.md#why-langgraph-vs-ad-hoc-glue)

| Piece | What it does |
|---|---|
| **planner → tool → critic** | Planner splits the task into 2–4 steps, tool runs them, critic approves or loops back to the planner |
| **retrieve → answer → judge** | RAG over a local Chroma store; the judge scores faithfulness and relevance, a rejection rewrites the query and retries |
| **FastAPI service** | `/health`, `/ask`, `/eval`, `/trace/{id}`, `/orchestrate`, OpenAPI UI at `/docs` |
| **SQLite trace log** | Node-by-node trace of every run, a $0 stand-in for LangSmith |
| **Terraform edge** | Cloudflare Worker proxy in `infra/cloudflare/`, created with a real `terraform apply` |

## Get started

You need Python 3.11+ and, for live runs, a DeepSeek API key (see `.env.example`).

```bash
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt

export DEEPSEEK_API_KEY=sk-...        # Windows PS: $env:DEEPSEEK_API_KEY="sk-..."
python examples/run_example.py
```

Serve the full API locally (the same app as the live Space), then open `http://localhost:7860/docs`:

```bash
uvicorn app.main:app --port 7860
```

Run the tests; no API key is needed because the LLM is mocked:

```bash
pytest -q
```

Or try the live service without installing anything:

```bash
curl https://langgraph-rag-proxy.auratum.workers.dev/health
```

More in [running and testing](docs/running.md).

## Showcases

### A RAG answer the judge has to approve

<img src="docs/assets/readme/rag.svg" alt="POST /ask on the live endpoint: the answer cites rag-eval-lab, hybrid mode recall@5 of 1.000; the DeepSeek judge returns faithful true, relevance 1.0, score 1.0, approved after 1 retry." width="800" />

<img src="docs/assets/readme/screen-live-docs.jpg" alt="The live demo's OpenAPI page with the /health, /ask, /eval, /trace and /orchestrate endpoints." width="800" />

<sub>Real screen: the live demo's API page on the Cloudflare edge endpoint.</sub>

```bash
curl https://langgraph-rag-proxy.auratum.workers.dev/ask \
  -H 'Content-Type: application/json' \
  -d '{"question":"Which retrieval mode had the best recall in rag-eval-lab?"}'
```

The answer comes back with inline source citations and the judge's verdict. If the judge rejects it, a
conditional edge rewrites the query and retrieves again. [Full captured response →](docs/deployment.md)

### The critic catches a failed step

<img src="docs/assets/readme/loop.svg" alt="run_retry_example.py with fail_first=True: the critic rejects pass 1 because the first step produced NO_OUTPUT, the graph routes back to the planner, and pass 2 is approved." width="800" />

```bash
python examples/run_retry_example.py
```

One tool step is forced to fail on the first pass. The real DeepSeek critic spots it, rejects the work, and
the graph loops back to the planner; the second pass is approved. The same loop-back is covered without an
LLM in `tests/test_orchestrator.py::test_graph_retries_then_approves`. [Full traces →](docs/examples.md)

### Deployed for $0 fixed cost

<img src="docs/assets/readme/deploy.svg" alt="terraform apply in infra/cloudflare adds 2 resources; the app runs on a free Hugging Face Space behind a free Cloudflare Worker; POST /eval on the 3-question golden set returned retrieval_hit_rate 1.0, mean_judge_score 1.0, all_approved true." width="800" />

The app runs on a free Hugging Face Space (Docker) and the edge proxy on the Cloudflare Workers free plan.
The only variable cost is the DeepSeek API (~$0.001 per question). `POST /eval` runs the three-question golden
set through the judge. [Deployment, cost model and teardown →](docs/deployment.md)

## How it works

```mermaid
graph TD;
    __start__([start]) --> planner
    planner(planner: LLM decomposes task) --> tool
    tool(tool: deterministic execution) --> critic
    critic(critic: LLM judges output)
    critic -. approved / retry-cap .-> __end__([end])
    critic -. rejected .-> planner
```

State flows through a single `OrchestratorState` (`TypedDict`) and is persisted per thread by the
`MemorySaver` checkpointer. The RAG graph has the same shape: `retrieve → answer → judge`, with a
`rewrite` node on the rejection edge. [Nodes, layout and design notes →](docs/architecture.md)

## Quality

- **18 tests** across the orchestrator, the RAG graph, the vector store and the API, with the LLM mocked so they run without a key.
- **CI** runs `ruff` and `pytest` on every push and pull request ([workflow](.github/workflows/ci.yml)).
- **Real runs captured, not invented**: the example traces and the live `/ask` response are unedited outputs from the DeepSeek API.
- **No secrets in the repo**: `DEEPSEEK_API_KEY` lives only in the Space secret store and a gitignored `.env`.

## Known limitations

- The tool step is a deterministic stand-in; swap it for a real API or search to do real work.
- The free Space may sleep after ~48 h idle; the first request wakes it (cold start ≈1 min).
- The demo corpus is small: the markdown files in `data/docs/`, ingested at startup.
- `MemorySaver` keeps checkpoints in memory, so they are lost when the process restarts.

## Documentation

| Page | Contents |
|---|---|
| [Live deployment](docs/deployment.md) | URLs, endpoints, captured live response, `/eval` result, cost model, Terraform |
| [Architecture](docs/architecture.md) | StateGraph diagram, planner → tool → critic roles, file layout, why LangGraph |
| [Running and testing](docs/running.md) | Local setup, API server, tests, CI |
| [Example runs](docs/examples.md) | Full end-to-end trace and the live loop-back retry trace |
