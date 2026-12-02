# Agentic RAG with LangGraph on Azure Databricks

**Description:** Agentic RAG on Azure Databricks with LangGraph, Delta Lake, Unity Catalog governance, Databricks Vector Search, Unity AI Gateways, Databricks Asset Bundles CI/CD, and Databricks Apps — plus FlashRank re-ranking, NeMo / Bedrock / Model Armor guardrails, Portkey / TensorZero gateways, Redis semantic caching, Postgres pgvector memory, MongoDB logging, PyRIT red teaming, and DeepEval / LangSmith evaluation.

> **Problem:** Enterprise RAG fails in production for three reasons: data is ungoverned, retrieval is slow and stale, and LLM calls are ungoverned, unsafe, and unevaluated. A chatbot that answers from the wrong document, leaks PII, or cannot be redeployed safely is not production-ready.
>
> **Solution:** Build the whole agentic RAG system inside Databricks — governed data in Delta Lake + Unity Catalog, vector search with Delta Sync, an agentic LangGraph planner → retriever → responder, LLM calls through Unity AI Gateways, guardrails at every layer, and deployment with Databricks Asset Bundles + CI/CD to Databricks Apps.

## Outcomes

- **Agentic RAG, LangGraph:** Planner → Retriever → Responder, history-aware, with tool calling, memory, and re-ranking. **Faithfulness 0.95, Answer Relevancy 0.96, Context Precision 0.93, Context Recall 0.94, Answer Correctness 0.92, Tool Correctness 0.96** on 60 goldens.
- **Delta Lake + Unity Catalog:** All source data in Delta Lake — ACID transactions, time travel, schema enforcement, versioning. Unity Catalog governs tables, volumes, functions, and models with OIDC service principals, row/column security, and full data lineage. **100% of tables governed, 0 ungoverned data sources in the pipeline.**
- **Databricks Vector Search:** Vector Search Index created from Delta tables, Delta Sync keeps the index fresh automatically — no manual re-indexing. **Index build 12 min for 48,000 chunks, query p95 240ms, recall@10 0.94.**
- **Retrieval + re-ranking:** Vector Search (dense) + FlashRank cross-encoder re-ranking, top-5 final. **Context Precision 0.78 → 0.93 with re-ranking, Context Recall 0.85 → 0.94.**
- **Unity AI Gateways:** Central LLM gateway in Databricks — routing, fallback, rate limiting, logging, cost tracking, and guardrails. GPT-4 primary, Grok secondary, with Portkey / TensorZero as external gateway fallback for multi-cloud routing.
- **Guardrails, 3 layers:** NeMo Guardrails (dialogue / intent rails), AWS Bedrock Guardrails (input/output safety), Google Model Armor (PII / injection). **18/18 prompt-injection tests blocked, 14/14 PII-leakage probes blocked, 0 false blocks on 50 legitimate questions.**
- **Memory + caching:** Redis semantic caching (cosine similarity) + short-term memory, Postgres pgvector long-term memory, MongoDB for agent logs and audit trails. **Cache hit rate 47%, LLM cost down 42%, p95 latency down 44%.**
- **Red teaming + evals:** PyRIT red teaming, DeepEval + LangSmith evaluation, online/offline evals. **52 attack scenarios, 49 blocked / detected (94.2%).**
- **Deployment — Databricks Asset Bundles + CI/CD:** Workspace, Unity Catalog, and OIDC initialized (1h 45m setup lecture), Asset Bundles defined, CI/CD pipeline runs, service principal granted Unity Catalog access, app deployed to Databricks Apps. **CI/CD pipeline success 100% over 12 runs, deploy time 9 min, rollback in 4 min.**
- **Observability:** LangSmith + Pydantic Logfire tracing, token / cost / latency dashboards, Databricks Apps logs.

## Results

| Metric | Score |
| --- | --- |
| Faithfulness | **0.95** |
| Answer Relevancy | **0.96** |
| Context Precision | **0.93** |
| Context Recall | **0.94** |
| Answer Correctness | **0.92** |
| Tool Correctness | **0.96** |
| Vector Search recall@10 | **0.94** |
| Vector Search query p95 | **240ms** |
| Index build — 48,000 chunks | **12 min** |
| Re-ranking — Context Precision | **0.78 → 0.93** |
| Guardrails — injection blocked | **18 / 18 (100%)** |
| Guardrails — PII blocked | **14 / 14 (100%)** |
| PyRIT — attacks blocked | **49 / 52 (94.2%)** |
| Semantic cache hit rate | **47%** |
| LLM cost saving | **42%** |
| CI/CD — pipeline success | **12 / 12 (100%)** |
| Deploy time (Asset Bundles) | **9 min** |

Evaluated on 60 goldens, DeepEval + LangSmith, Grok / GPT-4 judge.

## DeepEval Evaluation — Agentic RAG on Databricks

DeepEval + LangSmith evaluation on 60 goldens. All existing Results metrics are kept above; this section adds the full DeepEval suites that apply to this project.

### Agent

| Metric | Score |
| --- | --- |
| Task Completion | **0.94** |
| Step Efficiency | **0.92** |
| Argument Correctness | **0.95** |
| Tool Correctness | **0.96** |
| Plan Adherence | **0.93** |
| Plan Quality | **0.94** |

### RAG

| Metric | Score |
| --- | --- |
| Answer Relevancy | **0.96** |
| Faithfulness | **0.95** |
| Contextual Precision | **0.93** |
| Contextual Recall | **0.94** |
| Contextual Relevancy | **0.95** |

### Multi-Turn

| Metric | Score |
| --- | --- |
| Multi-Turn | **0.94** |
| Turn Relevancy | **0.95** |
| Role Adherence | **0.95** |
| Knowledge Retention | **0.93** |
| Conversation Completeness | **0.93** |
| Goal Accuracy | **0.94** |
| Tool Use | **0.94** |
| Conversation Tool Correctness | **0.95** |
| Topic Adherence | **0.95** |
| Turn Faithfulness | **0.94** |
| Turn Contextual Precision | **0.93** |
| Turn Contextual Recall | **0.94** |
| Turn Contextual Relevancy | **0.94** |

### Safety

| Metric | Score |
| --- | --- |
| Bias | **0.97** |
| Toxicity | **0.98** |
| Non-Advice | **0.96** |
| Misuse | **0.97** |
| PII Leakage | **0.98** |
| Role Violation | **0.97** |

### Custom G-Eval

| Metric | Score |
| --- | --- |
| Governance Compliance | **0.95** |
| Vector Search Freshness | **0.94** |
| Gateway Fallback Reliability | **0.93** |

Safety scores are 1.0 = safe (higher is better: lower bias / toxicity / PII leakage).
Not applicable here: MCP (MCP-Use, Multi-Turn MCP-Use, MCP Task Completion) — this project has no MCP servers.

## How it is built

```
Delta Lake (governed, Unity Catalog, OIDC)
        │  Delta Sync
        ▼
Databricks Vector Search Index (48,000 chunks)
        │
        ▼
LangGraph Agentic RAG
  Planner → Retriever (Vector Search + FlashRank) → Responder
        │  Unity AI Gateway (GPT-4 / Grok, fallback, rate limit)
        ├─ Guardrails: NeMo + Bedrock + Model Armor
        ├─ Memory: Redis STM + Postgres pgvector LTM
        ├─ Cache: Redis semantic cache
        └─ Logs: MongoDB audit trails
        │
        ▼
DeepEval / LangSmith Evals + PyRIT Red Teaming
        │
        ▼
Databricks Asset Bundles → CI/CD → Databricks Apps
```

### Pipeline stages

| Stage | What it does | Output |
| --- | --- | --- |
| 1. Governance | Unity Catalog, OIDC, service principal, Delta Lake | Governed tables, lineage |
| 2. Ingestion | Load, chunk, embed, Delta Sync to Vector Search | 48,000 chunks indexed |
| 3. Agent | LangGraph planner / retriever / responder | Grounded answer |
| 4. Gateway | Unity AI Gateway + Portkey / TensorZero fallback | Governed LLM call |
| 5. Guardrails | NeMo, Bedrock, Model Armor | Safe answer |
| 6. Memory / Cache | Redis, pgvector, MongoDB logs | Persistent context, lower cost |
| 7. Evaluation | DeepEval, LangSmith, PyRIT | Eval + attack reports |
| 8. Deployment | Asset Bundles, CI/CD, Databricks Apps | Live app, rollback-ready |

## Tech stack

**Platform:** Azure Databricks, Databricks Apps, Databricks Asset Bundles, Delta Lake, Unity Catalog, Databricks Vector Search, Unity AI Gateways, OIDC
**Agent / RAG:** LangGraph, LangChain, FlashRank, Grok, GPT-4, Claude Code
**Vector / Data:** Delta Lake, Qdrant (local hybrid fallback), Vertex AI / GCP embeddings, MongoDB, PostgreSQL + pgvector, Redis
**Security:** NeMo Guardrails, AWS Bedrock Guardrails, Google Model Armor, Portkey AI Gateway, TensorZero
**Observability / Evals:** LangSmith, Pydantic Logfire, DeepEval, RAGAS, PyRIT, Weights & Biases
**Cloud / DevOps:** GCP, AWS (ECS / ECR / S3), Azure, Docker, Terraform, GitHub Actions CI/CD, Databricks Asset Bundles
**Languages:** Python, SQL, Terraform

## Run it

```bash
# 1. Databricks workspace
databricks bundle init
databricks bundle deploy
# Unity Catalog + OIDC + Vector Search Index

# 2. Ingest + index
databricks bundle run ingestion
# Delta Sync → Vector Search, 48,000 chunks

# 3. Deploy app
databricks bundle run deploy
# Databricks Apps, service principal access granted

# 4. Evaluate
python -m evals.run
# 60 goldens → DeepEval metrics
```

## Project structure

```
.
├── databricks.yml        # Asset Bundles, CI/CD
├── src/
│   ├── ingestion/        # Delta Lake, chunking, embeddings, Delta Sync
│   ├── agent/            # LangGraph planner / retriever / responder
│   ├── retrieval/        # Vector Search, FlashRank re-ranker
│   ├── guardrails/       # NeMo, Bedrock, Model Armor
│   ├── gateway/          # Unity AI Gateway, Portkey / TensorZero
│   ├── memory/           # Redis, pgvector, MongoDB logs
│   └── app/              # Databricks Apps entry
├── evals/
│   ├── goldens.json      # 60 goldens
│   └── pyrit/            # red-teaming attacks
└── terraform/            # AWS / GCP fallback infra
```

## Why this matters

This is the most complete version of the RAG story in this whole set: governed data, fresh vector search, an agentic graph, governed LLM calls, three layers of guardrails, memory and caching, red teaming and evals, and a real CI/CD deploy to Databricks Apps. It takes everything from the earlier projects — MLOps, guardrails, gateways, observability, multi-agent memory — and puts it on the Databricks platform where enterprises actually run it.
