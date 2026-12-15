# Week 2 Assessment — Applied ML, NLP & LLM Engineering

Practical Python solutions covering data quality auditing, supervised/unsupervised ML, vector search, LLM cost/behavior analysis, and AI architecture frameworks.

## Project Summary

- **Task 1 (`task1_model_eval.py`):** Audits and cleans raw ticket records (`tickets_raw.csv` -> `tickets_clean.csv`), compares a frequency baseline against TF-IDF + Logistic Regression, and evaluates KMeans clustering.
- **Task 2 (`task2_semantic_search.py`):** Builds an FAQ vector index using sentence embeddings and NumPy cosine similarity, benchmarking semantic retrieval against keyword matching (`task2_semantic_search.md`).
- **Task 3 (`task3_llm_experiments.py`):** Analyzes token ratios via `tiktoken`, models monthly API spend, and tests output variance across temperatures and prompt guardrails (`task3_llm_experiments.md`).
- **Task 4 (`task4_decision_and_proposal.md`):** Maps five business cases to optimal tech stacks and presents a one-page RAG architecture proposal (`task4_decision_and_proposal.pdf`).

## Quickstart

1. Clone this repository and navigate into the folder.
2. Create a virtual environment and install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Run any task script directly:
   ```bash
   python task1_model_eval.py
   ```
