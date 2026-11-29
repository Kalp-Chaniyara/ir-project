# Contributions

IT550 Information Retrieval project "When Better Retrieval Misleads the LLM".
Team: Kalp Chaniyara and Zeel Dadhaniya.

We split the work by machine and by topic. Kalp ran everything that needs the LLM or the Wikipedia
index (an Apple Silicon Mac). Zeel worked on retrieval quality, evaluation and figures. Each of us
can explain our own half in the viva. The git history shows who committed what.

## Kalp Chaniyara: the LLM side

| Part | Files |
|---|---|
| Project skeleton, config, shared helpers and the paper's prompt | `config.yaml`, `src/common.py` |
| Local LLM wrapper: first-token probability of NO-RESPONSE, greedy answers | `src/llm.py` |
| Baseline A: BM25 on all 3,610 NQ-open questions, the 300-question sample | `scripts/01_bm25_baseline.py`, `scripts/02_sample_questions.py` |
| Query2Doc expansion and the BM25 top-50 runs for S1 and S2 | `scripts/03_query2doc.py`, `scripts/04_retrieve.py` |
| Distraction score of every question-passage pair (3,686 pairs) | `scripts/06_score_passages.py` |
| RAG answers for S1-S4, the filtered setups and the oracle (2,700 answers) | `scripts/07_rag_answers.py` |
| Baseline B runs on the paper's NQ data: P_nr check and 2,000 answers | `scripts/09_correlation_run.py` |
| Hand-picked examples | `scripts/11_examples.py`, `results/examples.md` |

## Zeel Dadhaniya: the retrieval and evaluation side

| Part | Files |
|---|---|
| All metrics (Hit, Precision, MRR, nDCG, DE, UDCG, answer outcome) with unit tests | `src/metrics.py`, `tests/test_metrics.py` |
| The answer-agreement distractor filter with unit tests | `src/filter.py`, `tests/test_filter.py` |
| Cross-encoder reranking and the S1-S4 top-5 contexts | `scripts/05_rerank.py`, `results/contexts/` |
| Evaluation tables and significance tests (McNemar, Wilcoxon) | `scripts/08_evaluate.py`, `results/tables/` |
| Baseline B correlation analysis, pooled and per question | `scripts/10_correlation_analysis.py` |
| Figures | `scripts/12_figures.py`, `figures/` |

## Together

- The project plan, the research questions and the scope decisions: k = 5, 300 questions,
  string-match labels.
- Checking each other's pushes before building on them.
- Analysis decisions, for example using pooled correlation as the main Table 4 result and reporting
  per-question correlation next to it.
- Reading the results and writing the limitations.
- The final report, the README results and the slides.