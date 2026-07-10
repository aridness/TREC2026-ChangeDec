# TREC Change Detection 2026 — Retrieval Client

![unipv logo](unipv-logo)

> ⚠️ **Repository Notice:** The core codebase for this project is currently hosted in a **private repository** to protect ongoing competition submissions, evaluation integrity, and collaborator privacy. This public repository serves as an open-source documentation hub and architectural blueprint of our system.

This project finds relevant news documents for the TREC Change Detection 2026
track. The data is a collection of news articles organised by the day they were published.

For each topic, and for **each day**, the system has to:

- find the documents that answer the topic's questions,
- rank those documents, and
- rank the questions by how much that day's news relates to them.

Results are sent to the track's API one day at a time. The API then puts them
together into the final result file.

The main idea of this client is its **four-step pipeline**, which ends with a
local Large Language Model (LLM) acting as the final judge of relevance.

## 1. The retrieval pipeline

For each topic on each day, documents pass through four steps. Each step keeps
fewer documents than the one before, but judges them more carefully:

```
                 topic narrative                       per-question
                       │                                     │
        ┌──────────────▼───────────────┐                     │
  (1)   │  BM25  (Terrier)   → top 20   │  keyword search     │
        └──────────────┬───────────────┘                     │
        ┌──────────────▼───────────────┐                     │
  (2)   │  MonoT5 cross-encoder → top 10│  neural rerank      │
        └──────────────┬───────────────┘                     │
        ┌──────────────▼───────────────┐ ◀───────────────────┘
  (3)   │  bi-encoder (BGE-small)       │  per-question scoring
        │  + score fusion               │  + linear fusion
        └──────────────┬───────────────┘
        ┌──────────────▼───────────────┐
  (4)   │  LLM gate (qwen2.5:7b)        │  keep / drop
        └──────────────┬───────────────┘
                        ▼
              surviving documents,
              ranked questions
```

1. **BM25 (keyword search).** A Terrier index is built from the day's   documents  
   and searched using the topic's narrative (the same query for every question in
   the topic). The top 20 documents are kept. This search runs once per topic per
   day, not once per question, because the next step is the expensive one.
2. **MonoT5 cross-encoder (neural rerank).** The model
   `castorini/monot5-base-msmarco` re-ranks the 20 documents and keeps the top 10.
3. **Bi-encoder + score fusion.** The model `BAAI/bge-small-en-v1.5` turns each of
   the ~10 documents and each **question** into vectors, then scores how close each
   document is to each question. The cross-encoder score and the bi-encoder score
   are scaled and combined into one final score:

   ```
   final_score = ALPHA · cross_encoder_score  +  BETA · bi_encoder_score
                 (ALPHA = 0.4)                     (BETA = 0.6)
   ```

   The bi-encoder scores are scaled using the highest and lowest values across all
   questions, so the real gap between questions is kept.
4. **LLM judge.** Documents below a fixed bi-encoder score
   (`BI_ENCODER_MIN_SCORE = 0.30`) are dropped. The rest are sent to a local
   `qwen2.5:7b-instruct` model (run by Ollama), which decides which documents
   actually answer the question. Questions with no documents left are skipped.
   The remaining questions are ranked by their best document's score, and each
   question keeps at most `DOCS_PER_QUESTION = 20` documents.

> The LLM only answers **yes or no** (relevant or not), it does not rank. Under the
> dev metric the order of relevant documents does not matter, so the only useful
> job for the LLM is the keep-or-drop decision.

---

## 2. Repository layout

The main files and folders:

- [`custom_client.py`](custom_client.py) — the main program. Runs the day-by-day
  loop and the pipeline.
- [`llm_judge.py`](llm_judge.py) — asks the LLM whether each document is relevant.
- [`recall_check.py`](recall_check.py) — checks how many correct docs BM25 can find.
- [`build_perday_qrels.py`](build_perday_qrels.py) — builds the answer key grouped
  by day.
- [`scoring.py`](scoring.py) — scores a finished run.
- [`kaggle_sccript.ipynb`](kaggle_sccript.ipynb) — runs the LLM on a Kaggle GPU.
- `cdet_api/` — the track's API (server + client). Installed as a package.
- `docs.db` — the document collection (~1,093 days).
- `settings.toml` — server settings.
- `*.jsonl` — topics and answer-key files (see below).
- `evaluation_runs/` — where each run's output is saved.

### Data files

- `dev-topics-all-docs.jsonl` — the input: topics, questions, and the correct doc
  ids.
- `dev-topics-perday.jsonl` — the answer key grouped by day (used for scoring).
- `dev-topics.jsonl` — topics only.
- `eng-docs.jsonl` — the source documents.

---

## 3. Prerequisites

The project's virtual environment `Arando_venv` already has everything installed.
All Python packages (with pinned versions) are listed in
[`requirements.txt`](requirements.txt). To recreate the environment from scratch:

```powershell
pip install -r requirements.txt
```

Three things **cannot** be installed by pip and must be set up separately (this is
also explained at the top of [`requirements.txt`](requirements.txt)):

- **Java** (JRE/JDK 11+) — PyTerrier needs it for BM25 indexing.
- **Ollama** — runs the `qwen2.5:7b-instruct` LLM (on Kaggle, see §5, or locally,
  see §7).
- **`cdet_api`** — the track's own package. It is not on public PyPI; use the wheel
  from the track organizers (already present in `Arando_venv`).

Activate the environment (Windows PowerShell):

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned
.\Arando_venv\Scripts\Activate.ps1
```

---

## 4. The API server

The client talks to a local server (the track API). This server gives out the
documents one day at a time and stores the results you send back. **Start it first,
in its own terminal, and leave it running:**

```powershell
.\Arando_venv\Scripts\Activate.ps1
fastapi dev Arando_venv\Lib\site-packages\cdet_api\server.py
```

It runs at **`http://127.0.0.1:8000`** (the client's default address) and reads
`docs.db` and `settings.toml` from the project folder. You can open the API docs
in a browser at `http://127.0.0.1:8000/docs`.

> The server remembers how far each run has got, using a token. It deletes runs
> that have been idle for **more than 2 days**, so finish (or resume) a long run
> within that time.

---

## 5. Running the LLM on Kaggle (main method)

The LLM judge needs a GPU to be fast enough. The notebook
[`kaggle_sccript.ipynb`](kaggle_sccript.ipynb) runs Ollama on a free Kaggle GPU and
connects it to your laptop through a Cloudflare tunnel.

1. Create a new **Kaggle notebook** and upload `kaggle_sccript.ipynb`.
2. In the right-hand panel: turn on **Internet**, and set
   **Accelerator → GPU T4 ×2**.
3. **Run all** cells in order:
   - Cell 1 installs and starts Ollama.
   - Cell 2 downloads the model `qwen2.5:7b-instruct` (~4.7 GB).
   - Cell 3 sets up the tunnel and prints a public URL.
4. Copy the URL it prints, **add `/api/generate`** to the end, and set it in the
   same PowerShell window you will run the client from:

   ```powershell
   $env:CDET_OLLAMA_URL="https://<your-tunnel>.trycloudflare.com/api/generate"
   ```

5. **Check it first:** open the URL (without `/api/generate`) in a browser. It
   should say *"Ollama is running"*.

> ⚠️ **The tunnel URL changes every time the Kaggle session restarts.** After a
> restart, run cell 3 again and update `CDET_OLLAMA_URL` to the new URL. Keep the
> Kaggle tab open while the client runs. If the session ends, the tunnel dies and
> the client gets an HTTP 502 error.

---

## 6. Running the client

In the PowerShell window where `CDET_OLLAMA_URL` is set (and with the API server
running from §4):

```powershell
# Full run over the whole collection
python custom_client.py dev-topics-all-docs.jsonl
```

If the LLM cannot be reached, the client stops right away with a clear message,
before doing any heavy work.

### Useful flags

- `-d N` — run only the first N days (good for a quick test).
- `-u URL` — where the API server is (default `http://127.0.0.1:8000`).
- `--resume RUN_DIR` — continue a run that stopped (see below).

A quick test run before starting the long one:

```powershell
python custom_client.py dev-topics-all-docs.jsonl -d 10
```

### Output

Each run creates a folder `evaluation_runs/my-run_<timestamp>/` with:

- `session.json` — the save point (token + days done so far).
- `cross_encoder_stats.csv` — score stats per topic per day.
- `my-run.json` — the **final result file**, written when the run finishes.

### Resuming a stopped run

The client saves its progress after **every finished day**. To continue, pass the
run's folder. It reuses the saved token, and the server carries on from where it
stopped:

```powershell
python custom_client.py dev-topics-all-docs.jsonl --resume evaluation_runs\my-run_<timestamp>
```

> If the run crashes in the middle of a day, that one day is lost: the server had
> already moved past it and will not give it again. Resuming continues from the
> next day.

---

## 7. Running the LLM locally (alternative)

Instead of Kaggle, you can run Ollama on your own computer:

```powershell
# install Ollama from https://ollama.com, then:
ollama serve
ollama pull qwen2.5:7b-instruct
```

The client uses the local address by default, so you do not need to set anything:

```
CDET_OLLAMA_URL  default → http://localhost:11434/api/generate
```

Running on CPU only is slow, so a local GPU is strongly recommended for this option.

---

## 8. Scoring a run

Scoring is done locally, with no internet needed. Build the per-day answer key once,
then score:

```powershell
# 1. Build the per-day answer key (only needed once, or when the answers change)
python build_perday_qrels.py

# 2. Score a finished run
python scoring.py --run evaluation_runs\my-run_<timestamp>\my-run.json `
                  --qrels dev-topics-perday.jsonl
```

`scoring.py` reports **NDCG′** (an NDCG score that rewards stopping at the right
point) at both levels of the task: the document ranking inside each
(question, day), and the ranking of questions on each day.

To see the best score the pipeline could reach (how many correct documents BM25
even finds), run the recall check:

```powershell
python recall_check.py            # fast, BM25 only
python recall_check.py --monot5   # also includes the rerank step
```

---

## 9. Settings reference

### Environment variables

- `CDET_OLLAMA_URL` — the LLM address. Set this to the Kaggle tunnel URL.
  Default: `http://localhost:11434/api/generate`.
- `CDET_LLM_MODEL` — the LLM model name. Default: `qwen2.5:7b-instruct`.

A `.env` file in the project folder is loaded automatically (`python-dotenv`), so
you can set these there instead of on the command line.

### Pipeline settings (in [`custom_client.py`](custom_client.py))

- `DOCS_PER_QUESTION` (20) — most documents kept per question.
- `BI_ENCODER_MIN_SCORE` (0.30) — lowest bi-encoder score allowed before the LLM.
- `ALPHA` / `BETA` (0.4 / 0.6) — score fusion weights (narrative vs. question).

---

## 10. Things to watch out for

- **The Kaggle tunnel URL changes on every restart.** Run cell 3 again and update
  `CDET_OLLAMA_URL`. An old URL gives an HTTP 502 error (tunnel up, but Ollama not
  reachable) or a "cannot resolve host" error (URL no longer exists).
- **Java can run out of memory on very long runs.** BM25 indexes are kept in memory
  ([`custom_client.py:53`](custom_client.py), `memory=True`). After ~900+ days the
  Java memory can fill up and crash with `OutOfMemoryError: Java heap space`.
  Resuming starts Java fresh and clears it. For a full run in one go, switch the
  index to disk (`memory=False`); the daily index folders are deleted automatically
  anyway.
- **The server deletes idle runs after 2 days.** Resume within that time, or the
  token is lost.
- **Keep three things running during a run:** the Kaggle session/tunnel, the local
  API server, and the client's PowerShell window (which holds `CDET_OLLAMA_URL`).
<img width="1024" height="401" alt="unipv-logo" src="https://github.com/user-attachments/assets/c9aee48c-aaab-4cba-bee0-962bb790569f" />
