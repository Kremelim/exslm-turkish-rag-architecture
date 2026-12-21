# ExSLM — Privacy-Preserving Turkish Enterprise RAG on a Single 24 GB GPU

> **Architecture & Evaluation Case Study** — Source code and partner documents remain private under capstone governance. All metrics below were measured on public Turkish legislation and synthetic stress corpora.

## Constraints
- **Hardware Ceiling:** Single **24 GB NVIDIA L4 GPU** co-hosting generator, embedder, and cross-encoder reranker (~19.2–20.4 GiB VRAM).
- **Privacy & Access Control:** Zero external API calls (KVKK-ready), strict pre-retrieval RBAC enforcement, and Turkish PII masking (TCKN, IBAN, phone, card, plate).
- **Morphology:** Agglutinative Turkish requires suffix-aware lexical matching alongside dense multilingual embeddings.

## End-to-End Architecture

```mermaid
flowchart TD
    Docs["PDF / Office Docs"] --> Router{"Scanned?"}
    Router -->|Digital| Docling["Docling + HybridChunker (mean 837 tok)"]
    Router -->|Scanned| MinerU["MinerU 2.5 OCR (2.80 s/pg)"]
    Docling & MinerU --> Qdrant[("Qdrant Exact int8 + RBAC Payload")]
    Query["User Query + Role"] --> Rewrite["Rule-Based Follow-Up Rewrite (0 ms)"]
    Rewrite --> RBAC["Pre-Retrieval RBAC Filter"]
    RBAC --> Dense["BGE-M3 Dense Top-50"]
    RBAC --> Lex["Turkish BM25 (Raw + 5-Char Prefix)"]
    Dense & Lex --> RRF["RRF (k=60) -> bge-reranker-v2-m3 Top-5"]
    RRF --> Gate{"G4++ Abstention Gate (0 ms, 0 GB)"}
    Gate -->|Low Evidence| Abstain["Safe Abstention"]
    Gate -->|Sufficient| LLM["vLLM Qwen3.5-9B FP8 + Lean Hardened Prompt"]
    LLM --> PII["Checksum Regex + modernbert-tr-pii-ner"]
```


## System Architecture & Query Workflow Diagrams

![ExSLM On-Premise Architecture & Trust Boundary](figures/fig1_architecture.png)

![ExSLM Query Workflow & Guardrails](figures/fig2_query_workflow.png)

## Retrieval Ablations & Measured Negative Results

![ExSLM Retrieval Ablations Chart](figures/fig3_retrieval_ablations.png)

## Verified Benchmarks (654-Question Dual-Judge Eval Suite)

| Dimension | Measured Result | Notes |
|---|---|---|
| **Retrieval Recall@5 (Role-Filtered)** | **92.2%** (`[90.0–94.2]`) | **+9.7 pp** over dense-only (`82.5%`); Hit@5 `95.7%`, MRR@10 `89.0%` |
| **Response Faithfulness** | **92.2%** | Cross-validated across 2 independent LLM judge families |
| **Warm p95 TTFT (24 GB L4)** | **1.557 s** | Target `< 3.0 s`; goodput `0.97` (1 user) / `0.84` (8 users) |
| **RBAC & Prompt Injection** | **0 / 39 leaks**, **0.0% doc injection** | Pre-retrieval ACL filter + `e15_lite + harden` |
| **Turkish PII Masking Recall** | **96.3%** (519 entities) | Hybrid checksum regex + NER (vs. Regex-only `69.6%`, NER-only `27.2%`) |
| **Abstention Gate (`G4++`)** | **0.689 F1** (533 QA) / **0.748 F1** (standalone) | **0 ms, 0 GB VRAM** — beat 18 GB `GLiDE 9B` (`0.671 F1`) |
| **Regression Suite** | **346+ tests** | Ingestion, RBAC, retrieval, PII, and stateful multi-turn (`95.5%`) |

## What We Measured and Killed (Negative Results)
- **HyDE:** `-15.5 pp` Recall@5 and `+7–9 s` latency overhead — dropped.
- **MMR Diversification:** Recall@5 dropped `91.3% → 78.7%` (`-12.6 pp`) — dropped.
- **HippoRAG 2 (Graph RAG):** `86.1%` Recall@5 at `1,513 ms` retrieval latency — dropped.
- **HNSW Approximate Search & Chroma:** `-3.5 pp` and `-3.4 pp` recall degradation under strict RBAC filters — replaced by Qdrant exact `int8`.
- **Verbose System Prompts (`e15_full`):** Increased document injection vulnerability to `21.7%` — replaced by lean hardened prompt (`0.0%`).
