# Arando — TREC 2026 Change Detection

<img width="1024" height="401" alt="unipv-logo" src="https://github.com/user-attachments/assets/c9aee48c-aaab-4cba-bee0-962bb790569f" />

Chronological news-monitoring and abstention system for the TREC 2026 Change Detection track ([TREC](https://trec.nist.gov/)).

> Pre-proceedings stub: full artifacts are withheld pending the February 2027 TREC 2026 proceedings under the *Agreement Concerning Dissemination of TREC Results* ([policy](https://trec.nist.gov/noads.html)).

## Problem & Approach

- Daily batch processing over a multi-year news stream with no future-document leakage and per-day index teardown
- Sparse-first retrieval and ranking (`BM25`, `SPLADE`) paired with explicit abstention/truncation for quiet topic-days
- Three submitted configurations exploring fixed cutoffs, score-gap truncation with historical anchors, and quantized LLM gating
- Document-first question ranking and heuristic thresholds treated as explicit limitations for future work

## Status

- Track entry: `Arando`, three validated runs in Evalbase
- Public metrics and cross-team comparisons: omitted publicly
