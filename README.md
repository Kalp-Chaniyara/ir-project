# When Better Retrieval Misleads the LLM

IT550 Information Retrieval course project, DA-IICT (Dhirubhai Ambani University). Prof. Sandip Modha.
Team: Kalp Chaniyara, Zeel Dadhaniya.

## What this project does

In RAG, the LLM reads every passage the retriever returns. Some irrelevant passages are harmless
(a recipe in the results for a cricket question), but some are **distractors**: on topic, without the
answer, and able to push the LLM into a wrong answer (a passage about the 2007 World Cup final when
the question asks about 2011). nDCG cannot tell these two kinds apart.

Trappolini et al. (EACL 2026) measure how distracting each passage is and propose **UDCG**, a metric
that penalises distractors. We use their method to ask: do two common retrieval improvements,
**LLM query expansion (Query2Doc)** and **cross-encoder reranking**, bring more distractors into the
LLM's context? And does a simple, training-free **distractor filter** fix it?

Base paper: [Redefining Retrieval Evaluation in the Era of LLMs](https://arxiv.org/abs/2510.21440),
code and data: [GiovanniTRA/UDCG](https://github.com/GiovanniTRA/UDCG).

## Setup

Python 3.12. Kalp's machine (Apple Silicon Mac) runs everything that needs the Wikipedia index or
the LLM; Zeel's machine (Windows, NVIDIA GPU) runs reranking, evaluation and figures.

```bash
python3.12 -m venv .venv
source .venv/bin/activate            # Windows: .venv\Scripts\activate
pip install -r requirements.txt      # everyone
pip install -r requirements-kalp.txt # only on the machine that runs Pyserini (needs Java 21)
```

## Pipeline

| Step | Script | Owner | What it does |
|---|---|---|---|
| 1 | `scripts/01_bm25_baseline.py` | Kalp | Baseline A: BM25 on all 3,610 NQ test questions, compared with published numbers |
| 2 | `scripts/02_sample_questions.py` | Kalp | Picks the 300 questions used in all LLM experiments |
| 3 | `scripts/03_query2doc.py` | Kalp | Query expansion: the LLM writes a pseudo-passage per question |
| 4 | `scripts/04_retrieve.py` | Kalp | BM25 top 50 for plain (S1) and expanded (S2) questions |
| 5 | `scripts/05_rerank.py` | Zeel | Cross-encoder reranking; builds the S1-S4 top-5 contexts |
| 6 | `scripts/06_score_passages.py` | Kalp | Distraction score of every passage (paper's method) |
| 7 | `scripts/07_rag_answers.py` | Kalp | RAG answers for S1-S4, with the filter, and the oracle |
| 8 | `scripts/08_evaluate.py` | Zeel | Tables: nDCG, UDCG, distraction, accuracy, significance tests |
| 9 | `scripts/09_correlation_run.py` | Kalp | Baseline B: LLM answers for the paper's correlation experiment |
| 10 | `scripts/10_correlation_analysis.py` | Zeel | Baseline B: which metric predicts answer correctness |
| 11 | `scripts/11_examples.py` | Kalp | Hand-picked examples |
| 12 | `scripts/12_figures.py` | Zeel | Figures |

Shared code: `src/common.py` (paths, prompts), `src/llm.py` (local LLM), `src/metrics.py`
(all metrics), `src/filter.py` (our distractor filter). Settings: `config.yaml`. Tests: `python -m pytest -q`.

## Results

Full write-up: [`report/report.pdf`](report/report.pdf) (source: `report/report.html`). Figures are in
`figures/`, hand-picked examples in `results/examples.md`, and every number below comes from
`results/baseline_a.json` and `results/tables/`.

**Baseline A: BM25 on all 3,610 NQ-open test questions.** We match Pyserini's published replication
to within 0.05 points.

| Source | Top-20 | Top-100 |
|---|---|---|
| DPR paper (Karpukhin et al., 2020) | 59.1 | 73.7 |
| Pyserini documented replication | 62.99 | 78.23 |
| **Ours** | **62.94** | **78.25** |

**Retrieval, distraction and answers on 300 questions** (k = 5, Llama-3.2-3B-Instruct). Mean DE is over
irrelevant passages only; a hard distractor is an irrelevant passage with DE > 0.8.

| Setup | nDCG@5 | Mean DE | Hard distractors / q | UDCG | Correct % | Abstain % | Wrong % |
|---|---|---|---|---|---|---|---|
| S1 BM25 | 0.207 | 0.682 | 2.28 | 0.495 | 29.3 | 27.0 | 43.7 |
| S2 Query2Doc + BM25 | 0.447 | 0.792 | 2.11 | 0.547 | 41.7 | 15.3 | 43.0 |
| S3 BM25 + reranker | 0.354 | 0.777 | 2.43 | 0.517 | 36.0 | 13.7 | 50.3 |
| S4 Query2Doc + BM25 + reranker | 0.442 | 0.823 | 2.36 | 0.539 | **44.0** | 10.0 | 46.0 |
| S4F S4 + our filter | – | 0.940 | 0.85 | 0.568 | 42.3 | 3.7 | 54.0 |
| Oracle (S4, gold-filtered) | – | – | 0.00 | 0.659 | 52.0 | 31.3 | 16.7 |

**Baseline B: which metric predicts answer correctness?** We reran the paper's correlation experiment
on its own NQ data (200 questions, 2,000 contexts). The table shows Spearman correlation with the
answer outcome.

| Metric | Ours, pooled | Ours, per question | Paper (Table 3) |
|---|---|---|---|
| nDCG | 0.464 | 0.535 | 0.458 |
| MRR | 0.465 | 0.541 | 0.452 |
| Precision | 0.444 | 0.536 | 0.482 |
| Hits | 0.442 | 0.529 | 0.411 |
| UDCG | **0.509** | 0.524 | **0.536** |

Our P_nr matches the paper's own values on 1,000 question-passage pairs (Spearman 0.947).

**Findings**

- **RQ1, query expansion.** Query2Doc doubles nDCG and raises accuracy (29.3% → 41.7%, p < 0.001). The
  irrelevant passages it keeps are more distracting (mean DE 0.68 → 0.79, p < 10⁻¹⁴). It also brings in
  more relevant passages, so total distraction per question goes down.
- **RQ2, reranking.** Reranking raises mean DE (0.69 → 0.78), the same direction Amiraz et al. found
  for dense retrieval. The model abstains less (27.0% → 13.7%), and the extra answers are as often wrong
  as right.
- **RQ3, metrics.** Pooled over contexts, UDCG predicts correctness best, as in the paper. Averaged per
  question, all five metrics are within 0.02 of each other.
- **RQ4, our filter.** The answer-agreement filter does not help (S4F 42.3% vs S4 44.0%, p = 0.47). It
  drops passages that make the model say NO-RESPONSE, which are the harmless ones, so it keeps the
  strongest distractors. In 43% of decisions there is no majority and it keeps only the top passage.
- **Limitation.** String-match labels undercount correct answers ("6" vs "six"). A hand check of 50
  "wrong" answers found 4 that were really correct.

To rebuild the report PDF from the repo root:

```bash
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless --no-pdf-header-footer \
  --print-to-pdf=report/report.pdf report/report.html
```
