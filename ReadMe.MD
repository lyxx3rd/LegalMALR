# LegalMALR: Multi-Agent Query Understanding and LLM-Based Reranking for Chinese Statute Retrieval

This repository contains the official implementation of **LegalMALR**, a framework for Chinese statute retrieval that integrates **multi-agent query understanding** with **LLM-based reranking**.

📄 Paper: https://arxiv.org/abs/2601.17692

---

## Overview

Statute retrieval is an essential component of legal assistance systems and judicial decision support. However, real-world legal queries are often **implicit, multi-issue, and expressed in colloquial language**, making it difficult for traditional retrieval systems to identify relevant statutes accurately. :contentReference[oaicite:0]{index=0}

To address these challenges, we propose **LegalMALR**, a retrieval framework that combines:

- **Multi-Agent Query Understanding System (MAS)**  
  Generates diverse, legally grounded reformulations of the input query to improve retrieval coverage.

- **GRPO-based Policy Optimization**  
  Uses *Generalized Reinforcement Policy Optimization (GRPO)* to stabilize and optimize the multi-agent rewriting process.

- **LLM-based Reranking Module**  
  A large language model performs legal reasoning over candidate statutes to produce the final ranking. :contentReference[oaicite:1]{index=1}

The system significantly improves statute retrieval performance compared with strong **RAG-based baselines**, demonstrating the benefits of combining multi-perspective query interpretation with LLM reasoning. :contentReference[oaicite:2]{index=2}

---

## Framework

LegalMALR consists of two main stages:

### 1. Multi-Agent Query Understanding (MAS)

A group of specialized agents generates complementary interpretations of the input query, including:

- Legal concept extraction
- Query rewriting
- Query decomposition
- Scenario clarification

These reformulated queries are used to perform **iterative dense retrieval**, expanding the candidate statute set.

### 2. LLM-based Reranking

The aggregated candidate statutes are evaluated by a large language model, which performs **natural-language legal reasoning** to determine statutory relevance and produce the final ranking.

---

## Dataset: CSAID

We introduce **CSAID**, a dataset of difficult Chinese legal queries designed for statute retrieval research.

- **118 challenging Chinese legal queries**
- **Multiple statutory labels per query**
- Focused on **implicit and multi-issue legal reasoning scenarios**

Dataset repository:

https://github.com/lyxx3rd/CSAID


---

## Experimental Benchmarks

LegalMALR is evaluated on:

- **CSAID** (proposed dataset)
- **STARD** Chinese statute retrieval benchmark

Results show consistent improvements over dense retrieval and RAG-based pipelines in both **in-distribution** and **out-of-distribution** settings.

---

## Repository Status

⚠️ **Code Release Plan**

This repository is currently under active development.

To comply with the academic review process:

- Core implementation details will be **gradually released**
- Additional components will be made public **after the paper completes the peer-review process**

We appreciate your patience and interest in our work.

---

## Citation

If you find this work useful, please cite:

```bibtex
@misc{li2026legalmalrmultiagentqueryunderstandingllmbased,
      title={LegalMALR:Multi-Agent Query Understanding and LLM-Based Reranking for Chinese Statute Retrieval}, 
      author={Yunhan Li and Mingjie Xie and Gaoli Kang and Zihan Gong and Gengshen Wu and Min Yang},
      year={2026},
      eprint={2601.17692},
      archivePrefix={arXiv},
      primaryClass={cs.IR},
      url={https://arxiv.org/abs/2601.17692}, 
```