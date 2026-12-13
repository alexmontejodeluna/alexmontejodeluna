# Alejandro Montejo de Luna

**AI Engineer** · Machine learning, LLMs and business process automation  
Córdoba, Spain · [LinkedIn](https://www.linkedin.com/in/alexmdl/) · [All repositories](https://github.com/alexmontejodeluna?tab=repositories)

I work on integrating AI into business software. I planned AI adoption for several SMEs at the European Chamber of Commerce and teach professionals how to use AI with business data. I am a PhD student at the University of Córdoba, researching AI applications in business.

### [Probar demo · Invoice automation](https://htmlpreview.github.io/?https://raw.githubusercontent.com/alexmontejodeluna/ai-workflow-automation-engine/625f7ca8c638f08fe83083e0b608d691221aa4d1/examples/invoice_lab/web/index.html)

Change the invoice amount, retry a failed delivery or test a restricted role. Four projects work together on synthetic data. The browser runs a trained text classifier and displays a recorded Ollama result for the ambiguous case. The ERP is simulated.

[Integrated Python code](https://github.com/alexmontejodeluna/ai-workflow-automation-engine/tree/main/examples/invoice_lab) · [Real Qwen inference and test run](https://github.com/alexmontejodeluna/ai-workflow-automation-engine/actions/runs/48916690092)

## Applied AI projects

These Python and FastAPI prototypes use public datasets and synthetic fixtures. The figures below describe the test runs. Each repository documents how to reproduce the results and where the approach falls short.

| Project | Engineering decision | Test result |
| --- | --- | --- |
| [Spanish RAG that says "no consta"](https://github.com/alexmontejodeluna/spanish-local-rag-eval) | Measure whether a local assistant (BM25 + multilingual E5, Qwen3-1.7B on CPU) says when the answer is not in the documents, and what a score threshold, a citation check and a second-pass verifier add. | Public SQAC data, 6,235 Spanish paragraphs · Hybrid retrieval: **75.8%** of answers in the top 3. With the answer removed, the model still answered **23.0%** of questions; the three checks together brought it to **17.0%** and cost 6 points of correct answers. A manual review traces 20 of 30 such answers to a similar document about something else. |
| [Local text-to-SQL with guardrails](https://github.com/alexmontejodeluna/local-text-to-sql-eval) | Let a local model (Qwen2.5-Coder-1.5B, CPU only) query databases from questions in English and Spanish, behind a syntax-tree guard, a SQLite authorizer and a read-only connection. | Public Spider data, the same 1,034 questions in both languages · **64.4%** correct in English, **54.7%** in Spanish. The model wrote harmful SQL for 12 of 27 hand-written requests (9 data-changing statements); with the three controls, **0** did any harm. |
| [Document anonymisation benchmark](https://github.com/alexmontejodeluna/document-anonymization-eval) | Measure what rules with checksums, Presidio with spaCy and a local LLM (Qwen3-1.7B) let through before documents reach an external AI service; the API fails closed when a detector breaks. | Public Spanish and English financial documents, 989 labelled values · Visible personal data: **50.4%** with Presidio, **34.7%** with the LLM, **20.9%** with all three combined. A manual review of 50 leaks is published with the results. |
| [Local LLM cascade](https://github.com/alexmontejodeluna/local-llm-cascade-eval) | Measure when a local LLM is worth calling: a classic classifier answers when confident, and Qwen2.5-1.5B (llama.cpp, CPU only) re-ranks its top 3 intents when it is not. | Public Bitext data, 540 test messages, 27 intents · With 5 labels per intent: **81.1% → 87.8%**. With 25, sending every message to the LLM scored 92.4% against 97.4% for the classic model; the cascade reached **98.3%** while calling the LLM on 8% of messages. |
| [Invoice automation](https://github.com/alexmontejodeluna/ai-workflow-automation-engine) | Check the supplier and totals, deduplicate submissions, retry temporary ERP failures and route uncertain invoices to a person. | [100-invoice recovery test](https://github.com/alexmontejodeluna/ai-workflow-automation-engine/tree/main/examples/erp_recovery) · A lost acknowledgement led to **20 extra postings** with blind retries and **zero** with receiver-enforced idempotency. |
| [CRM–ERP record linkage](https://github.com/alexmontejodeluna/ai-workflow-automation-engine/tree/main/examples/crm_linkage) | [Explore the trade-off](https://htmlpreview.github.io/?https://raw.githubusercontent.com/alexmontejodeluna/ai-workflow-automation-engine/a267eabc3424a2535010f685c55f8cee90e74a6d/examples/crm_linkage/index.html) between matching records and flagging conflicts for review. | With 400 of 2,000 synthetic customers absent from the ERP, the validated cutoff and conflict checks yielded **1 false link and 479 reviews**. Taking the best available candidate produced 399 false links. |
| [Hybrid ML and LLM routing](https://github.com/alexmontejodeluna/hybrid-ml-llm-process-router) | Use a cache, business rules and calibrated ML before calling a language model. Escalate uncertain, high-risk requests for review. | [Spanish and English evaluation](https://github.com/alexmontejodeluna/hybrid-ml-llm-process-router/tree/main/examples/bilingual_eval) · Qwen and a hybrid gate each routed **57/60** correctly. The gate would have avoided nine calls, all in English. |
| [Support queue prioritisation](https://github.com/alexmontejodeluna/hybrid-ml-llm-process-router/tree/main/examples/morning_queue) | [Try the 08:00 simulator](https://htmlpreview.github.io/?https://raw.githubusercontent.com/alexmontejodeluna/hybrid-ml-llm-process-router/79ba3b4d9870b3245dd3129ab05dc9c956685907/examples/morning_queue/index.html) to compare logistic regression with two rules using a public ServiceNow log. | All tickets fit in the original holdout. In an exploratory busy period the model identified **249 vs 229** cases without a resolution or closure in 24 h compared with oldest-first, with 290 picks per method. |
| [Call volume forecasting](https://github.com/alexmontejodeluna/hybrid-ml-llm-process-router/tree/main/examples/peak_hour) | [Choose a support window](https://htmlpreview.github.io/?https://raw.githubusercontent.com/alexmontejodeluna/hybrid-ml-llm-process-router/a1f71c4a16dec94f41a31d932b21ecba2ca12dbc/examples/peak_hour/index.html) or [simulate the queue](https://github.com/alexmontejodeluna/hybrid-ml-llm-process-router/tree/main/examples/peak_hour/capacity) under three capacity assumptions. | Across 40 held-out workdays, ridge cut forecast MAE by **18.4%** versus the weekly profile, but its one-hour windows coincided with **379 fewer calls**. |
| [SQL and document retrieval](https://github.com/alexmontejodeluna/enterprise-sql-rag-integration-api) | Check access and transaction dates before quoting internal procedures. [Try the policy demo](https://htmlpreview.github.io/?https://raw.githubusercontent.com/alexmontejodeluna/enterprise-sql-rag-integration-api/d50ca35a796565441c198903855704bd7c9696e6/examples/dated_policies/demo.html) | **15 of 15** cross-role attempts blocked. [32 synthetic cases](https://github.com/alexmontejodeluna/enterprise-sql-rag-integration-api/tree/main/examples/dated_policies) yielded 28 exact sources and 4 referrals for review with SQL. |
| [AI appointment changes](https://github.com/alexmontejodeluna/enterprise-sql-rag-integration-api/tree/main/examples/appointment_change) | [Try both confirmation orders](https://htmlpreview.github.io/?https://raw.githubusercontent.com/alexmontejodeluna/enterprise-sql-rag-integration-api/9a3d10f8a0c7deec8f53e41080163f519cf6ec74/examples/appointment_change/index.html) and inspect 32 bilingual Qwen responses. | In 100 forced conflicts per design, cancelling first lost **100** original appointments. A conditional SQLite transaction lost **0**. Both prevented double booking. |
| [LLM privacy gateway](https://github.com/alexmontejodeluna/llm-dlp-eu-ai-act-gateway) | Pseudonymise supported identifiers, block credentials and keep raw personal data out of audit logs. | Across **264 sensitive prompts**, verbatim leaks fell from 69 with the regex baseline to 0 with validation. Names and addresses are outside the detector’s scope. |

## Other AI evaluation projects

| Repository | Focus area | Benchmark highlights |
| --- | --- | --- |
| [`rag-hallucination-faithfulness-eval`](https://github.com/alexmontejodeluna/rag-hallucination-faithfulness-eval) | RAG Verification & LLMOps | Claim-level faithfulness verifier with numeric grounding, polarity/modality alignment, and citation matching lifting subtle hallucination recall from `16.7%` (lexical) / `50.0%` (cosine) to **`100.0%` (`0.984 F1`)** at `0.020 ms/case`. |
| [`llm-structured-invoice-eval`](https://github.com/alexmontejodeluna/llm-structured-invoice-eval) | Intelligent Document Processing | Multi-locale Pydantic v2 invoice extraction with OCR digit repair & VAT reconciliation (`40.0% → 100.0%` Micro-F1), catching **6/6** arithmetic mismatch traps with zero bad ERP auto-postings (includes optional local Ollama JSON-mode adapter). |

---

## Selected Data, Analytics & Security Engineering Projects

| Repository | Domain & Verified Outcome |
| --- | --- |
| [TarjetaLab](https://github.com/alexmontejodeluna/ai-workflow-automation-engine/tree/main/examples/tarjetalab) | [Interactive payment QA tool](https://htmlpreview.github.io/?https://raw.githubusercontent.com/alexmontejodeluna/ai-workflow-automation-engine/ca894122986d02ddebb787b57ca47e7a71e0c265/examples/tarjetalab/index.html) for seven Stripe sandbox scenarios. [12 automated tests](https://github.com/alexmontejodeluna/ai-workflow-automation-engine/actions/runs/49008841913) check 500 synthetic records, export formats and input limits. |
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

- **AI, ML & NLP:** Python, NumPy, scikit-learn, Pydantic v2, Hybrid RAG (BM25 + TF-IDF + RRF), Model Calibration (Temperature Scaling, Platt/PAVA), Prompt & Agent Security, Structured LLM Outputs (Ollama / OpenAI-compatible APIs), local GGUF models with llama.cpp and grammar-constrained decoding
- **Backend, Integration & Containers:** FastAPI, REST APIs, SQL / SQLite (Window Functions, CTEs, Read-Only Query Guards), Circuit Breakers, Docker, Pytest, Git
- **Governance, Security & Cloud:** GDPR / EU AI Act / ISO/IEC 27001:2022 Controls, Data Loss Prevention (DLP), RBAC, Terraform HCL / IAM Policy-as-Code, AWS & Azure fundamentals
