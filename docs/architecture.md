[← Back to README](../README.md)

## Overview

[![CI](https://github.com/VMG-Emjan/langgraph-orchestrator/actions/workflows/ci.yml/badge.svg)](https://github.com/VMG-Emjan/langgraph-orchestrator/actions/workflows/ci.yml)

A **formal, framework-based multi-agent orchestration** system built with
**LangGraph**. It implements a classic **planner → tool → critic** loop as a
compiled **`StateGraph`** with **conditional routing** (`add_conditional_edges`)
and a **`MemorySaver`** checkpointer for state persistence. The planner and
critic are real LLM agents (DeepSeek, OpenAI-compatible); the tool step is
deterministic so runs are reproducible and CI needs no API key.

This repo is a minimal, runnable reference for **LangGraph multi-agent
orchestration** — the kind of formal orchestration framework (vs. ad-hoc glue)
that production agent systems are built on.

# Architecture

## Architecture

```mermaid
graph TD;
    __start__([start]) --> planner
    planner(planner: LLM decomposes task) --> tool
    tool(tool: deterministic execution) --> critic
    critic(critic: LLM judges output)
    critic -. approved / retry-cap .-> __end__([end])
    critic -. rejected .-> planner
```

![StateGraph](../assets/graph.png)

### planner → tool → critic pattern

| Node | Role | Backed by |
|------|------|-----------|
| **planner** | Decomposes the task into 2–4 ordered sub-tasks | DeepSeek LLM |
| **tool** | Executes each sub-task, collects outputs | Deterministic function (swap for a real API/search) |
| **critic** | Judges whether the outputs satisfy the task | DeepSeek LLM |

The **critic** drives a **conditional edge**: on approval (or when the retry cap
is hit) the graph routes to `END`; otherwise it loops **back to the planner**
with the critique, so the plan improves on the next pass. State flows through a
single typed `OrchestratorState` (`TypedDict`) and is persisted per-thread by
the `MemorySaver` checkpointer.

## Layout

```
src/state.py        OrchestratorState TypedDict (task, plan, results, retries…)
src/nodes.py        planner_node, tool_node, critic_node, route_after_critic
src/graph.py        StateGraph wiring + conditional edges + checkpointer
src/rag.py          Chroma store (ONNX MiniLM embedding; hash embedding for offline tests)
src/rag_state.py    RagState TypedDict (question, query, docs, verdict, retries…)
src/rag_nodes.py    retrieve, answer, judge (DeepSeek), rewrite + route_after_judge
src/rag_graph.py    RAG StateGraph: retrieve -> answer -> judge -> (rewrite loop)
app/main.py         FastAPI service (/health /ask /eval /trace /orchestrate)
app/tracing.py      SQLite trace log (LangSmith stand-in)
data/docs/          demo corpus ingested at startup
infra/cloudflare/   Terraform: CF Worker edge proxy (real apply, $0)
Dockerfile          python:3.12-slim + uvicorn :7860 (HF Space)
examples/run_example.py    end-to-end run against real DeepSeek
examples/render_graph.py   renders assets/graph.png (Mermaid)
tests/              pytest suite (LLM mocked → CI needs no key)
```

## Why LangGraph (vs. ad-hoc glue)

Wiring agents together with plain function calls or a workflow tool (n8n, cron,
scripts) breaks down once you need **cycles, conditional branching, and durable
state**. LangGraph gives those as first-class primitives:

- **`StateGraph` + typed state** — one explicit state object, not implicit
  kwargs threaded by hand.
- **`add_conditional_edges`** — the critic can loop back or finish based on
  runtime output; a DAG-only tool can't express this retry cycle.
- **Checkpointer (`MemorySaver`)** — state is persisted per thread, so a run is
  resumable and inspectable instead of vanishing between calls.
- **Deterministic testing** — nodes are plain functions, so the LLM is mocked
  and the control flow is unit-tested without spending tokens.

That is the difference between *orchestrating* agents and just *calling* them.

[← Back to README](../README.md)
