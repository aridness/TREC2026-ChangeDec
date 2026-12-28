# Architecture Overview

Non-code system design for **Arando** in the TREC 2026 Change Detection track. 
## Shared Daily Loop

- Fetches one day's articles chronologically with no access to future documents
- Builds a temporary in-memory index per day, scores topics, submits outputs, and deletes the index to prevent leakage
- Returns empty outputs (abstention) when no candidates survive filtering

## Submitted Runs

| Run | Core Mechanism | Truncation / Abstention Strategy |
| :--- | :--- | :--- |
| Run 1 (Baseline) | Lexical retrieval + score filter + sparse reranking | Fixed top-k cap and score floor |
| Run 2 (Adaptive) | Wider lexical retrieval + historical anchor injection + dual/IDF-weighted sparse scoring | Dynamic maximum-gap cutoff (stricter of raw vs. IDF-weighted drop), then anchor removal |
| Run 3 (Gated) | Lexical retrieval + score filter + quantized LLM gate + sparse reranking | Topic-level LLM relevance gate prior to reranking; full-day abstention on negative decision |

### Run 1 — Fixed-Cutoff Baseline
- Establishes a simple sparse-first reference pipeline without historical state or LLM calls.
- Prioritizes predictable latency and straightforward candidate filtering.

### Run 2 — Dynamic Gap Cutoff with Anchors
- Retains previously seen example documents as reference anchors during scoring, then strips them before output.
- Uses score-gap heuristics to adapt list length to daily signal sharpness rather than a fixed cap.

### Run 3 — LLM-Gated Selection
- Inserts a quantized instruction-tuned relevance check on short candidate excerpts before reranking.
- Trades recall risk for stronger day-level abstention on quiet streams.

## Limitations & Trade-Offs

- Question ranking is secondary to document filtering and abstention across all three runs.
- Filtering rules and gating granularity are heuristic/topic-level rather than calibrated per question.
- Designed for offline/batch track evaluation; treat as experimental rather than production-ready.
