<h1 align="center">Hi, I'm Dmitry Voropaev 👋</h1>

<p align="center">
  <b>AI Architect</b> · <b>Tech Lead</b> · <b>Python Developer</b><br/>
  CPython contributor · MSc student in Artificial Intelligence at ITMO University
</p>

<p align="center">
  <a href="https://t.me/voropaev_dy">
    <img src="https://img.shields.io/badge/Telegram-26A5E4?logo=telegram&logoColor=white" alt="Telegram"/>
  </a>
</p>

---

### Open source

I contribute to CPython and the tools I use to build, serve, and evaluate AI systems.

**CPython** · [What’s New in Python 3.16](https://github.com/python/cpython/blob/60d0167bd7c8bbe9ec6908ae8b33050544b201b7/Doc/whatsnew/3.16.rst#L1599-L1607) credits my [fix for `gzip` and `tarfile`](https://github.com/python/cpython/pull/158125). An archive named `model.tgz` now records `model.tar` as its original filename. My [`array.array` help fix and regression test](https://github.com/python/cpython/pull/158040) shipped in [3.14.9](https://github.com/python/cpython/blob/v3.14.9/Misc/NEWS.d/3.14.9.rst#L899-L905) and [3.15.1](https://github.com/python/cpython/blob/v3.15.1/Misc/NEWS.d/3.15.1.rst#L1943-L1949).

| Project | Selected merged contributions |
| --- | --- |
| NVIDIA TensorRT-LLM & AIPerf | Made the VisionArena benchmark [respect the requested prompt count](https://github.com/NVIDIA/TensorRT-LLM/pull/20101) and [preserved task dependencies across warmup](https://github.com/ai-dynamo/aiperf/pull/1846). |
| NVIDIA NeMo Agent Toolkit | [Handled MCP tool properties that conflict with Pydantic field names](https://github.com/NVIDIA/NeMo-Agent-Toolkit/pull/2442) and [fixed tool selection for grouped functions](https://github.com/NVIDIA/NeMo-Agent-Toolkit/pull/2445). |
| Anthropic Buffa | Added [strict decoding for unknown JSON fields](https://github.com/anthropics/buffa/pull/464) and [bounded allocations in reflective JSON parsing](https://github.com/anthropics/buffa/pull/466). |
| Microsoft PyRIT | Built [scorers for ANSI escape sequences](https://github.com/microsoft/PyRIT/pull/2688) and a [DecodingTrust toxicity dataset loader](https://github.com/microsoft/PyRIT/pull/1821). |
| Agent2Agent SDKs | Fixed [cancellation propagation in Python](https://github.com/a2aproject/a2a-python/pull/1402) and [task filtering at the timestamp boundary in Java](https://github.com/a2aproject/a2a-java/pull/1428). |
| MLflow & Pydantic Logfire | [Preserved image inputs in chat conversion](https://github.com/mlflow/mlflow/pull/27308) and [added reasoning token counts to Anthropic traces](https://github.com/pydantic/logfire/pull/3040). |

I also report bugs with reproducible examples. My [MCP Inspector report](https://github.com/modelcontextprotocol/inspector/issues/3328) led to a [fix for the CLI changing the types of JSON arguments](https://github.com/modelcontextprotocol/inspector/pull/3349).

<details>
<summary><b>146 merged pull requests across 46 public repositories</b> · December 2026</summary>

**Python**  
[CPython](https://github.com/python/cpython/pulls?q=is%3Apr+author%3Av0ropaev+is%3Amerged) (4) · [Pydantic Logfire](https://github.com/pydantic/logfire/pulls?q=is%3Apr+author%3Av0ropaev+is%3Amerged) (2)

**Agents and evaluation**  
[NeMo Agent Toolkit](https://github.com/NVIDIA/NeMo-Agent-Toolkit/pulls?q=is%3Apr+author%3Av0ropaev+is%3Amerged) (19) · [A2A Python](https://github.com/a2aproject/a2a-python/pulls?q=is%3Apr+author%3Av0ropaev+is%3Amerged) (3) · [A2A Java](https://github.com/a2aproject/a2a-java/pulls?q=is%3Apr+author%3Av0ropaev+is%3Amerged) (3) · [PyRIT](https://github.com/microsoft/PyRIT/pulls?q=is%3Apr+author%3Av0ropaev+is%3Amerged) (6) · [Presidio](https://github.com/data-privacy-stack/presidio/pulls?q=is%3Apr+author%3Av0ropaev+is%3Amerged) (2) · [ogx](https://github.com/ogx-ai/ogx/pulls?q=is%3Apr+author%3Av0ropaev+is%3Amerged) (6) · [llguidance](https://github.com/guidance-ai/llguidance/pulls?q=is%3Apr+author%3Av0ropaev+is%3Amerged) (1)

**Inference and benchmarks**  
[TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM/pulls?q=is%3Apr+author%3Av0ropaev+is%3Amerged) (1) · [Model Optimizer](https://github.com/NVIDIA/Model-Optimizer/pulls?q=is%3Apr+author%3Av0ropaev+is%3Amerged) (3) · [LLM Compressor](https://github.com/vllm-project/llm-compressor/pulls?q=is%3Apr+author%3Av0ropaev+is%3Amerged) (1) · [AIPerf](https://github.com/ai-dynamo/aiperf/pulls?q=is%3Apr+author%3Av0ropaev+is%3Amerged) (3) · [aitune](https://github.com/ai-dynamo/aitune/pulls?q=is%3Apr+author%3Av0ropaev+is%3Amerged) (5) · [NIXL](https://github.com/ai-dynamo/nixl/pulls?q=is%3Apr+author%3Av0ropaev+is%3Amerged) (3) · [modelexpress](https://github.com/ai-dynamo/modelexpress/pulls?q=is%3Apr+author%3Av0ropaev+is%3Amerged) (1) · [nvbench](https://github.com/NVIDIA/nvbench/pulls?q=is%3Apr+author%3Av0ropaev+is%3Amerged) (1)

**GPU infrastructure**  
[NVIDIA Container Toolkit](https://github.com/NVIDIA/nvidia-container-toolkit/pulls?q=is%3Apr+author%3Av0ropaev+is%3Amerged) (5) · [k8s-device-plugin](https://github.com/NVIDIA/k8s-device-plugin/pulls?q=is%3Apr+author%3Av0ropaev+is%3Amerged) (3) · [gpu-operator](https://github.com/NVIDIA/gpu-operator/pulls?q=is%3Apr+author%3Av0ropaev+is%3Amerged) (1) · [go-nvlib](https://github.com/NVIDIA/go-nvlib/pulls?q=is%3Apr+author%3Av0ropaev+is%3Amerged) (2) · [go-nvml](https://github.com/NVIDIA/go-nvml/pulls?q=is%3Apr+author%3Av0ropaev+is%3Amerged) (1) · [Grove](https://github.com/ai-dynamo/grove/pulls?q=is%3Apr+author%3Av0ropaev+is%3Amerged) (3) · [Snapshot](https://github.com/ai-dynamo/snapshot/pulls?q=is%3Apr+author%3Av0ropaev+is%3Amerged) (1) · [topograph](https://github.com/dsx-ai-factory/topograph/pulls?q=is%3Apr+author%3Av0ropaev+is%3Amerged) (1)

**Training and data**  
[NVFlare](https://github.com/NVIDIA/NVFlare/pulls?q=is%3Apr+author%3Av0ropaev+is%3Amerged) (10) · [AIStore](https://github.com/NVIDIA/aistore/pulls?q=is%3Apr+author%3Av0ropaev+is%3Amerged) (9) · [DALI](https://github.com/NVIDIA/DALI/pulls?q=is%3Apr+author%3Av0ropaev+is%3Amerged) (5) · [TransformerEngine](https://github.com/NVIDIA/TransformerEngine/pulls?q=is%3Apr+author%3Av0ropaev+is%3Amerged) (1) · [earth2studio](https://github.com/NVIDIA/earth2studio/pulls?q=is%3Apr+author%3Av0ropaev+is%3Amerged) (2) · [multi-storage-client](https://github.com/NVIDIA/multi-storage-client/pulls?q=is%3Apr+author%3Av0ropaev+is%3Amerged) (2) · [tilus](https://github.com/NVIDIA/tilus/pulls?q=is%3Apr+author%3Av0ropaev+is%3Amerged) (2) · [warp](https://github.com/NVIDIA/warp/pulls?q=is%3Apr+author%3Av0ropaev+is%3Amerged) (1)

**NVIDIA NeMo**  
[Automodel](https://github.com/NVIDIA-NeMo/Automodel/pulls?q=is%3Apr+author%3Av0ropaev+is%3Amerged) (4) · [Switchyard](https://github.com/NVIDIA-NeMo/Switchyard/pulls?q=is%3Apr+author%3Av0ropaev+is%3Amerged) (3) · [Emerging-Optimizers](https://github.com/NVIDIA-NeMo/Emerging-Optimizers/pulls?q=is%3Apr+author%3Av0ropaev+is%3Amerged) (3) · [DataDesigner](https://github.com/NVIDIA-NeMo/DataDesigner/pulls?q=is%3Apr+author%3Av0ropaev+is%3Amerged) (3) · [Gym](https://github.com/NVIDIA-NeMo/Gym/pulls?q=is%3Apr+author%3Av0ropaev+is%3Amerged) (2) · [Curator](https://github.com/NVIDIA-NeMo/Curator/pulls?q=is%3Apr+author%3Av0ropaev+is%3Amerged) (2) · [Run](https://github.com/NVIDIA-NeMo/Run/pulls?q=is%3Apr+author%3Av0ropaev+is%3Amerged) (1)

**LLM tooling and observability**  
[MLflow](https://github.com/mlflow/mlflow/pulls?q=is%3Apr+author%3Av0ropaev+is%3Amerged) (2) · [OpenLIT](https://github.com/openlit/openlit/pulls?q=is%3Apr+author%3Av0ropaev+is%3Amerged) (6) · [openllmetry](https://github.com/traceloop/openllmetry/pulls?q=is%3Apr+author%3Av0ropaev+is%3Amerged) (1) · [weaviate-python-client](https://github.com/weaviate/weaviate-python-client/pulls?q=is%3Apr+author%3Av0ropaev+is%3Amerged) (1) · [haystack-core-integrations](https://github.com/deepset-ai/haystack-core-integrations/pulls?q=is%3Apr+author%3Av0ropaev+is%3Amerged) (1) · [Anthropic Buffa](https://github.com/anthropics/buffa/pulls?q=is%3Apr+author%3Av0ropaev+is%3Amerged) (4)

[View all merged contributions on GitHub](https://github.com/search?q=author%3Av0ropaev+is%3Apr+is%3Amerged+is%3Apublic+-user%3Av0ropaev&type=pullrequests)

</details>

### 👨‍💻 About me
- 🤖 **AI Architect / Tech Lead** — designing LLM-powered systems and agent tooling (MCP).
- 🏗️ **On-prem AI platform, end-to-end** — architecture & delivery lead of a closed-contour RAG platform (corporate-document Q&A + OCR + integrations) for a regulated enterprise: import-substitution stack, path to FSTEC-K2 / 152-FZ compliance.
- 🚀 **High-load backend & infrastructure** — distributed systems, Kubernetes, observability & monitoring, CI/CD.
- 🛡️ **Digital audit & AI security** — zero-trust APIs, LLM red-teaming, secure authentication.
- 🎓 **BSc in Information Security** (Computer Systems Security) · @uniyar.
- 🐍 **Python-first.** Most of what I build runs on FastAPI + async Python.

### 🧰 Tech Stack

**Languages &amp; Async**
<p>
  <img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/AsyncIO-3776AB?logo=python&logoColor=white"/>
</p>

**Web &amp; API**
<p>
  <img src="https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white"/>
  <img src="https://img.shields.io/badge/Aiohttp-2C5BB4?logo=aiohttp&logoColor=white"/>
  <img src="https://img.shields.io/badge/Django-092E20?logo=django&logoColor=white"/>
  <img src="https://img.shields.io/badge/Django_REST-A30000?logo=django&logoColor=white"/>
  <img src="https://img.shields.io/badge/OpenAI--compatible_API-412991"/>
</p>

**AI / LLM**
<p>
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?logo=langchain&logoColor=white"/>
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?logo=langgraph&logoColor=white"/>
  <img src="https://img.shields.io/badge/LangSmith-1C3C3C?logo=langchain&logoColor=white"/>
  <img src="https://img.shields.io/badge/LangFlow-1C3C3C?logo=langflow&logoColor=white"/>
  <img src="https://img.shields.io/badge/LLM-5E35B1"/>
  <img src="https://img.shields.io/badge/AI_Agents-7C3AED"/>
  <img src="https://img.shields.io/badge/RAG-0EA5E9"/>
  <img src="https://img.shields.io/badge/KAG-0891B2"/>
  <img src="https://img.shields.io/badge/CAG-0D9488"/>
  <img src="https://img.shields.io/badge/MCP-000000?logo=modelcontextprotocol&logoColor=white"/>
  <img src="https://img.shields.io/badge/Tool_Calling-334155"/>
</p>

**LLM Serving &amp; Gateway**
<p>
  <img src="https://img.shields.io/badge/vLLM-FDB515"/>
  <img src="https://img.shields.io/badge/Qwen_3-615CED"/>
  <img src="https://img.shields.io/badge/LiteLLM-1A1A2E"/>
  <img src="https://img.shields.io/badge/Hybrid_local%E2%86%94cloud_routing-5E35B1"/>
  <img src="https://img.shields.io/badge/Fine--tune_(LoRA)-7C3AED"/>
</p>

**RAG &amp; Retrieval**
<p>
  <img src="https://img.shields.io/badge/OpenSearch-005EB8?logo=opensearch&logoColor=white"/>
  <img src="https://img.shields.io/badge/bge--m3_+_reranker-0EA5E9"/>
  <img src="https://img.shields.io/badge/Hybrid_BM25+dense_(RRF)-0891B2"/>
  <img src="https://img.shields.io/badge/Pre--retrieval_ACL-B45309"/>
</p>

**Document Ingestion / OCR**
<p>
  <img src="https://img.shields.io/badge/Docling-1C3C3C"/>
  <img src="https://img.shields.io/badge/PaddleOCR-0062B0"/>
  <img src="https://img.shields.io/badge/Qwen_VL-615CED"/>
</p>

**AI Security &amp; Masking**
<p>
  <img src="https://img.shields.io/badge/Presidio-0078D4"/>
  <img src="https://img.shields.io/badge/Natasha_(RU_NER)-2C5BB4"/>
  <img src="https://img.shields.io/badge/PII_pseudonymization-B45309"/>
  <img src="https://img.shields.io/badge/Prompt--injection_defense-334155"/>
</p>

**Vector &amp; Graph Stores**
<p>
  <img src="https://img.shields.io/badge/FAISS-0668E1?logo=meta&logoColor=white"/>
  <img src="https://img.shields.io/badge/Qdrant-DC244C?logo=qdrant&logoColor=white"/>
  <img src="https://img.shields.io/badge/Neo4j-008CC1?logo=neo4j&logoColor=white"/>
</p>

**Databases &amp; Storage**
<p>
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white"/>
  <img src="https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white"/>
  <img src="https://img.shields.io/badge/SQLAlchemy-D71F00?logo=sqlalchemy&logoColor=white"/>
  <img src="https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white"/>
  <img src="https://img.shields.io/badge/Valkey-697BF7"/>
  <img src="https://img.shields.io/badge/Elasticsearch-005571?logo=elasticsearch&logoColor=white"/>
  <img src="https://img.shields.io/badge/Amazon_S3-569A31"/>
  <img src="https://img.shields.io/badge/MinIO-C72E49?logo=minio&logoColor=white"/>
  <img src="https://img.shields.io/badge/RustFS_(S3)-CE422B"/>
</p>

**Messaging &amp; Tasks**
<p>
  <img src="https://img.shields.io/badge/Celery-37814A?logo=celery&logoColor=white"/>
  <img src="https://img.shields.io/badge/Apache_Kafka-231F20?logo=apachekafka&logoColor=white"/>
  <img src="https://img.shields.io/badge/NATS-27AAE1?logo=natsdotio&logoColor=white"/>
  <img src="https://img.shields.io/badge/RabbitMQ-FF6600?logo=rabbitmq&logoColor=white"/>
</p>

**DevOps &amp; Infra**
<p>
  <img src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white"/>
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white"/>
  <img src="https://img.shields.io/badge/Helm-0F1689?logo=helm&logoColor=white"/>
  <img src="https://img.shields.io/badge/Nginx-009639?logo=nginx&logoColor=white"/>
  <img src="https://img.shields.io/badge/Ansible-EE0000?logo=ansible&logoColor=white"/>
  <img src="https://img.shields.io/badge/Astra_Linux_SE-1B2A4A"/>
  <img src="https://img.shields.io/badge/Closed--contour_/_offline_bundle-6B6B6B"/>
</p>

**Identity &amp; AuthZ**
<p>
  <img src="https://img.shields.io/badge/Keycloak-4D4D4D?logo=keycloak&logoColor=white"/>
  <img src="https://img.shields.io/badge/OPA_(Open_Policy_Agent)-566069"/>
  <img src="https://img.shields.io/badge/OpenBao_(secrets)-FFD814"/>
  <img src="https://img.shields.io/badge/JWT-000000?logo=jsonwebtokens&logoColor=white"/>
  <img src="https://img.shields.io/badge/mTLS_/_Zero--Trust-334155"/>
</p>

**CI/CD &amp; Code Quality**
<p>
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white"/>
  <img src="https://img.shields.io/badge/GitLab_CI%2FCD-FC6D26?logo=gitlab&logoColor=white"/>
  <img src="https://img.shields.io/badge/GitFlow_+_AI_PR_review-0F766E"/>
  <img src="https://img.shields.io/badge/SBOM_/_SPDX_license--gate-334155"/>
  <img src="https://img.shields.io/badge/Pytest-0A9EDC?logo=pytest&logoColor=white"/>
  <img src="https://img.shields.io/badge/mypy-2A6DB2"/>
  <img src="https://img.shields.io/badge/Ruff-D7FF64?logo=ruff&logoColor=black"/>
  <img src="https://img.shields.io/badge/Black-000000"/>
</p>

**Observability**
<p>
  <img src="https://img.shields.io/badge/Prometheus-E6522C?logo=prometheus&logoColor=white"/>
  <img src="https://img.shields.io/badge/Grafana-F46800?logo=grafana&logoColor=white"/>
  <img src="https://img.shields.io/badge/Perses-3B82F6"/>
  <img src="https://img.shields.io/badge/VictoriaLogs-621773"/>
  <img src="https://img.shields.io/badge/Langfuse_(LLM_tracing)-1A1A2E"/>
  <img src="https://img.shields.io/badge/Ragas_(RAG_eval)-0EA5E9"/>
  <img src="https://img.shields.io/badge/Sentry-362D59?logo=sentry&logoColor=white"/>
</p>

**Frontend**
<p>
  <img src="https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB"/>
  <img src="https://img.shields.io/badge/Nuxt-00DC82?logo=nuxt&logoColor=white"/>
</p>

### 🚀 Featured Projects
- **On-prem AI platform** _(private / enterprise)_ — architecture & delivery lead of a closed-contour RAG assistant over corporate documents (regulations, contracts, scans) + OCR + integrations. Local LLM serving (**vLLM + Qwen 3**) behind a provider-pluggable **LiteLLM** gateway with deployment profiles (`local` / `hybrid` / `closed-contour`); hybrid retrieval (**Qdrant + OpenSearch + bge-m3 + reranker, RRF**) with **pre-retrieval ACL**; a **masking egress-filter** (Presidio + Natasha) so only pseudonymized text leaves the perimeter; **license-clean BOM** (SBOM + SPDX-gate) for boxed resale. Designed for FSTEC-K2 / 152-FZ.
- **[knowbase](https://github.com/v0ropaev/knowbase)** — Git-versioned, provenance-grounded knowledge layer extracted from a codebase, served to humans and AI agents via MCP.
- **[zta-internal-api-prototype](https://github.com/v0ropaev/zta-internal-api-prototype)** — Zero-Trust architecture for internal APIs: mutual TLS, JWT, RFC 8705 certificate-bound tokens; FastAPI reference with a central PDP, attack demos and benchmarks.
- **[enhanced-jwt-safeguards](https://github.com/v0ropaev/enhanced-jwt-safeguards)** — Secure authentication on FastAPI: JWT with rate limiting, revocation and refresh.

### 🛡️ AI Security &amp; Red-Teaming
Tools I work with

**[PyRIT](https://github.com/v0ropaev/PyRIT)** · **[garak](https://github.com/v0ropaev/garak)** · **[NeMo Guardrails](https://github.com/v0ropaev/Guardrails)** · **[LiteLLM](https://github.com/v0ropaev/litellm)** · **[Giskard](https://github.com/v0ropaev/giskard-oss)** · **[OpenLLMetry](https://github.com/v0ropaev/openllmetry)**
