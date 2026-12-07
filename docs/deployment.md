[← Back to README](../README.md)

# Live deployment

## 🌐 Live deployment (RAG + judge + orchestration)

The graphs are **deployed and publicly reachable** — open-source LangGraph
served by FastAPI, no managed LangGraph Platform, no LangSmith:

| Layer | URL | Provisioned by |
|-------|-----|----------------|
| App (Hugging Face Space, Docker, free tier) | https://auratum-langgraph-rag-orchestrator.hf.space | `huggingface_hub` push |
| Edge endpoint (Cloudflare Worker, free plan) | https://langgraph-rag-proxy.auratum.workers.dev | **real `terraform apply`** (`infra/cloudflare/`) |

The live service adds a second StateGraph — a **RAG pipeline with a real LLM
judge**: `retrieve → answer → judge`, where the DeepSeek judge scores
faithfulness/relevance and a conditional edge loops back through a **query
rewrite** on rejection.

```
GET  /health           liveness + indexed chunk count
POST /ask              RAG answer + judge verdict + node trace
POST /eval             golden question set through the judge
GET  /trace/{id}       node-by-node trace of a past run (SQLite, $0 LangSmith stand-in)
POST /orchestrate      planner→tool→critic demo with live fail_first retry loop-back
GET  /docs             OpenAPI UI
```

Try it:

```bash
curl https://langgraph-rag-proxy.auratum.workers.dev/health

curl https://langgraph-rag-proxy.auratum.workers.dev/ask \
  -H 'Content-Type: application/json' \
  -d '{"question":"Which retrieval mode had the best recall in rag-eval-lab?"}'
```

Real response captured from the live endpoint (DeepSeek judge, unedited):

```json
{
  "answer": "The best recall was achieved by hybrid mode with a recall@5 of 1.000 [rag-eval-lab]. Graph mode had a p95 latency of 418 ms [rag-eval-lab].",
  "verdict": {"faithful": true, "relevance": 1.0, "score": 1.0,
              "reason": "Answer directly addresses both parts of the question, is fully supported by context, and contains no hallucinated claims."},
  "approved": true, "retries": 1
}
```

`POST /eval` on the live service returned `retrieval_hit_rate: 1.0`,
`mean_judge_score: 1.0`, `all_approved: true` over the 3-question golden set.

**Cost model:** HF Space free tier + Cloudflare Workers free plan (100k req/day)
+ GitHub free = **$0 fixed**. Only variable cost is the DeepSeek API
(~$0.001/question). `DEEPSEEK_API_KEY` lives only in the Space secret store and
local `.env` (gitignored). Teardown: `terraform destroy` in `infra/cloudflare/`
removes the worker; deleting the Space removes the app. The free Space may
sleep after ~48h idle — first request wakes it (cold start ≈1 min).

```
terraform apply  ->  Apply complete! Resources: 2 added, 0 changed, 0 destroyed.
                     (cloudflare_workers_script.rag_proxy,
                      cloudflare_workers_script_subdomain.rag_proxy)
```

[← Back to README](../README.md)
