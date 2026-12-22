# Mahendra Santoshrao Gharad

**Associate AI Engineer @ Tata Consultancy Services (TCS) | Agentic AI & MCP Systems Architect**  
Pune, Maharashtra, India • [LinkedIn](https://www.linkedin.com/in/mahendra-s-gharad/) • [GitHub](https://github.com/mahendragharad)

---

### Engineering Focus

I design and build stateful, production-oriented **Agentic AI applications**, **Model Context Protocol (MCP) servers**, and **evaluation-driven RAG pipelines**. My work centers on bridging natural-language reasoning with deterministic enterprise execution—enforcing strict state guardrails, OAuth2 credential isolation, self-healing error recovery, and end-to-end observability.

* **Core Domains:** Multi-Step Agent Orchestration, MCP Tool Integration, Corrective & Multimodal RAG, LLM Gateways & Routing, Automated Evaluation Harnesses
* **Current Role:** Associate AI Engineer (AI & ST Unit, TCS) — architecting enterprise workflow accelerators across procurement, IT self-healing, identity verification, knowledge reconciliation, and voice troubleshooting

---

### Featured Systems & Architecture

#### 1. Autonomous PR-to-PO Agentic System (ERPNext Integration)
*Full-stack agentic procurement system automating the end-to-end Purchase Requisition to Purchase Order lifecycle.*  
🔗 [Source Code](https://github.com/mahendragharad/Agentic-PR-to-PO-ERPNext) • [Project Walkthrough](https://lnkd.in/p/dGbvvqDn)

* **Deterministic State Guardrails (LangGraph):** Enforces domain prerequisites beyond native ERP constraints—blocking draft PR conversions prior to submission and preventing PO deletion before formal cancellation, paired with Human-in-the-Loop (HITL) approval checkpoints.
* **Zero-Trust MCP Gateway:** Standalone MCP server hosted on Railway behind an isolated OAuth2 authentication client gateway for authorized ERPNext API execution.
* **Resilient LLM Gateway & Routing (LiteLLM):** Routes primary low-latency tool calls to `llama-3.3-70b-versatile` (Groq) with automated fallback to `openai/gpt-oss-120b`, per-user rate limiting, token-overflow protection, and intent-based query routing.
* **Self-Healing & Memory Management:** Intercepts backend validation errors to guide user recovery without breaking session state, backed by sliding-window memory pruning and a structured PR/PO state ledger.
* **Deployment & Observability:** Asynchronous FastAPI backend (Render), Streamlit frontend (Streamlit Cloud), and full trace/decision evaluation via Langfuse.

#### 2. Query Intelligence Hub — Modular RAG Platform
*End-to-end retrieval-augmented generation engine built around clean service separation and two-stage semantic ranking.*

* **Retrieval & Reranking Pipeline:** Combines `BAAI/bge-small-en-v1.5` dense embeddings in ChromaDB with `BAAI/bge-reranker-base` cross-encoder reranking to filter context noise before generation.
* **Hybrid Model Execution:** FastAPI + Streamlit architecture running local inference via Ollama (`Gemma3:4B`) with fallback routing to NVIDIA `Nemotron-3-Ultra-550B`.

#### 3. Enterprise Agentic Accelerators (TCS – AI & ST Unit)
*Architected rapid, cloud-deployed proof-of-concept systems with production security and governance patterns:*

* **Procurement & IT Self-Healing Agents:** Built GCP-hosted MCP servers wrapped in isolated OAuth/credential gateways with HITL confirmation gates and Langfuse tracing for enterprise procurement and endpoint cache remediation workflows.
* **Agentic KYC & Voice Troubleshooting (Kore.ai):** Modularized Python verification services into GCP-deployed MCP tools integrated with Kore.ai, and built a voice-enabled diagnostic agent for automated connectivity troubleshooting.
* **Cross-Repository Discrepancy Detection:** Engineered an MCP integration with Glean Orchestrator across Google Drive and Notion to surface cross-document conflicts and structured resolutions.

---

### Technical Stack

| Layer | Technologies & Tools |
| :--- | :--- |
| **Agentic Orchestration & Protocols** | LangGraph, LangChain, Model Context Protocol (MCP), Kore.ai, Glean Orchestrator, Human-in-the-Loop (HITL) |
| **LLMs, Gateways & Routing** | LiteLLM Gateway, Groq (`Llama-3.3-70B-Versatile`, `GPT-OSS-120B`), NVIDIA NIM / Nemotron, Ollama |
| **RAG, Embeddings & Vector Search** | Hybrid Search (Dense + BM25), Structure & Layout-Aware Chunking, `BGE-large`, `Nomic-Embed-Vision`, Cohere Rerank, Qdrant, ChromaDB |
| **Observability & Evaluation** | Langfuse (Tracing & Decision Evals), Context Relevance / Precision / Recall, Corrective RAG (CRAG) Threshold Loops, `pytest` |
| **Backend, Auth & Cloud** | Python, FastAPI, Pydantic, OAuth2, REST APIs, SQLite / PostgreSQL / Redis, Google Cloud Platform (GCP), Render, Railway, Streamlit |

---

### Recognition & Milestones

* **1st Place Winner — TCS AI Friday Hackathon (2025):** Led a 5-member team (22 competing teams) in a 9-hour sprint to build a multi-source Agentic RAG system for standardized training SOP generation using structure-aware chunking, `BGE-large`, Qdrant, Cohere Rerank, and automated retrieval evaluation.
* **Top 5 Finalist — TCS Pune Regional Grand Finale:** Led engineering in a 48-hour regional championship (27 winning teams) to build a multimodal automotive diagnostic assistant using layout-aware parsing, `Nomic-Embed-Vision`, Qdrant Hybrid Search, and an 85%-threshold Corrective RAG (CRAG) loop.
* **Guest Speaker — AI & Agentic Engineering:** Invited back to alma mater to mentor students on real-world AI Engineering, Forward Deployed Engineering (FDE), and production agent architectures.

---

### GitHub Activity

![Mahendra's GitHub Stats](https://vercel.app)
![Top Languages](https://vercel.app)
