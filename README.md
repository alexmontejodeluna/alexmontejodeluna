# Alejandro Montejo de Luna

**AI Engineer · Production Machine Learning, GenAI/LLMs & Enterprise Process Automation**  
[LinkedIn (`alexmdl`)](https://www.linkedin.com/in/alexmdl/) · [GitHub Repositories](https://github.com/alexmontejodeluna?tab=repositories)

---

## Engineering Focus

I design, evaluate, and ship **production AI, data, and security systems** that integrate cleanly with existing company software while keeping cost, latency, privacy, and auditability under control:

- **Hybrid AI Architecture (ML + Rules + LLMs):** Confidence-calibrated routing cascades that solve routine work with deterministic rules and classical ML at ~0.5 ms and zero API cost, escalating only genuinely ambiguous requests to Small or Frontier LLMs.
- **Enterprise Systems & Data Integration:** Read-only SQL/ERP guards, pre-retrieval RBAC-filtered hybrid search (BM25 + TF-IDF + RRF), and fault-tolerant 3-state circuit breakers around legacy connectors.
- **AI Privacy, Anonymization & Governance:** Checksum-validated PII pseudonymisation (`DNI`/`NIE` mod-23, `IBAN` mod-97, Luhn, secret entropy gates) before prompts leave the corporate perimeter, EU AI Act / GDPR policy routing, and PII-free HMAC audit logs.
- **Reliable Automation & Evaluation:** Structured extraction with arithmetic/schema self-repair, claim-level RAG hallucination verification, data-quality contract gates, and automated `pytest` + reproducible benchmark suites.

---

## Featured Production & AI Engineering Repositories

| Repository | Focus Area | Verified Engineering Highlights |
| --- | --- | --- |
| [`enterprise-sql-rag-integration-api`](https://github.com/alexmontejodeluna/enterprise-sql-rag-integration-api) | Enterprise SQL + RAG + Resilience | FastAPI + Docker service blocking **100% (20/20)** SQL mutation/comment/schema-dump attacks (vs `10%` naive filter), **0%** cross-role RBAC leaks across SQL & hybrid BM25+TF-IDF RAG (`100%` Recall@3), and **70%** ERP outage availability via 3-state circuit breaker (`p95: 850ms → 42ms`). |
| [`hybrid-ml-llm-process-router`](https://github.com/alexmontejodeluna/hybrid-ml-llm-process-router) | Hybrid ML / LLM Architecture | FastAPI + Docker 5-tier cascade (`Cache -> Rules -> Temperature-Calibrated ML -> Small LLM -> Frontier LLM + HITL`). Across 3 held-out seeds (`2026`, `7`, `42`), matches or beats Always-Frontier accuracy (**`99.0%`** vs `98.7%`) while cutting API cost **`−76.6% to −79.4%`** and mean latency **`−74.7%` (`0.45ms` median)**. |
| [`ai-workflow-automation-engine`](https://github.com/alexmontejodeluna/ai-workflow-automation-engine) | End-to-End Process Automation | FastAPI + Docker + SQLite idempotent workflow engine (business-rule gate, SHA-256 idempotency ledger, bounded retries, replayable DLQ & HITL approval queue): **0** duplicate/invalid ERP bookings, **100%** transient `503` recovery, and **100%** DLQ/HITL isolation across `150` operational events. |
| [`llm-dlp-eu-ai-act-gateway`](https://github.com/alexmontejodeluna/llm-dlp-eu-ai-act-gateway) | AI Privacy, DLP & EU AI Act | FastAPI + Docker gateway validating DNI/NIE, IBAN, Luhn cards & entropy-filtered secrets with reversible pseudonymisation and PII-free HMAC logs. Cut prompt leak rate **`26.1% → 0%`** and benign false alarms **`50.4% → 0%`** across `504` labelled prompts (`120` look-alike traps). |
| [`rag-hallucination-faithfulness-eval`](https://github.com/alexmontejodeluna/rag-hallucination-faithfulness-eval) | RAG Verification & LLMOps | Claim-level faithfulness verifier with numeric grounding, polarity/modality alignment, and citation matching lifting subtle hallucination recall from `16.7%` (lexical) / `50.0%` (cosine) to **`100.0%` (`0.984 F1`)** at `0.020 ms/case`. |
| [`llm-structured-invoice-eval`](https://github.com/alexmontejodeluna/llm-structured-invoice-eval) | Intelligent Document Processing | Multi-locale Pydantic v2 invoice extraction with OCR digit repair & VAT reconciliation (`40.0% → 100.0%` Micro-F1), catching **6/6** arithmetic mismatch traps with zero bad ERP auto-postings (includes optional local Ollama JSON-mode adapter). |

---

## Selected Data, Analytics & Security Engineering Projects

| Repository | Domain & Verified Outcome |
| --- | --- |
| [`prompt-injection-guard-eval`](https://github.com/alexmontejodeluna/prompt-injection-guard-eval) | OWASP LLM01/LLM02 firewall combining Unicode/Base64 deobfuscation, RAG-context scanning & output DLP (`ASR: 86.7% → 0.0%`, `FRR: 30.0% → 0.0%`). |
| [`ai-production-release-gate`](https://github.com/alexmontejodeluna/ai-production-release-gate) | LLMOps paired-bootstrap regression gate, schema/safety/cost/`p95` SLA checks & canary auto-rollback API (`100%` defective releases blocked vs `33.3%` accuracy-only CI). |
| [`sme-policy-rag-eval`](https://github.com/alexmontejodeluna/sme-policy-rag-eval) | Section-aware Markdown chunking + BM25/TF-IDF Hybrid RRF + abstention gate (`Recall@3: 54.2% → 100.0%`, `MRR: 0.979`). |
| [`sql-data-quality-contract-gate`](https://github.com/alexmontejodeluna/sql-data-quality-contract-gate) | Declarative 7-gate SQLite + PSI distribution-drift CI gate blocking **5/5** corrupted batches before BI ingestion (`0` false blocks). |
| [`api-sla-drift-monitor`](https://github.com/alexmontejodeluna/api-sla-drift-monitor) | FastAPI + SQLite SRE tail-latency (`p99` MAD) & multi-window burn-rate monitor (`100%` recall, `0%` false-alarm windows across `38,250` events). |
| [`cloud-iam-drift-auditor`](https://github.com/alexmontejodeluna/cloud-iam-drift-auditor) | Static Terraform HCL & IAM JSON Policy-as-Code scanner mapped to ISO/IEC 27001:2022 Annex A with diff-aware PR merge gating (`0.11s`). |
| [`iso27001-evidence-mapper`](https://github.com/alexmontejodeluna/iso27001-evidence-mapper) | Automated ISO 27001:2022 control validator backed by a SHA-256 tamper-evident SQLite audit ledger. |
| [`sme-training-roi-warehouse`](https://github.com/alexmontejodeluna/sme-training-roi-warehouse) | SQL-first Medallion (`Bronze -> Silver -> Gold`) Kimball Star Schema warehouse with 8 automated SQL quality assertions. |

---

## Technical Stack

- **AI, ML & NLP:** Python, NumPy, scikit-learn, Pydantic v2, Hybrid RAG (BM25 + TF-IDF + RRF), Model Calibration (Temperature Scaling, Platt/PAVA), Prompt & Agent Security, Structured LLM Outputs (Ollama / OpenAI-compatible APIs)
- **Backend, Integration & Containers:** FastAPI, REST APIs, SQL / SQLite (Window Functions, CTEs, Read-Only Query Guards), Circuit Breakers, Docker, Pytest, Git
- **Governance, Security & Cloud:** GDPR / EU AI Act / ISO/IEC 27001:2022 Controls, Data Loss Prevention (DLP), RBAC, Terraform HCL / IAM Policy-as-Code, AWS & Azure fundamentals
