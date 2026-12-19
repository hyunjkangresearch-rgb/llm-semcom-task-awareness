# When Knowing the Task Means Doing the Task: Decision Transmission in LLM-Based Task-Oriented Semantic Communication

This repository contains the code, data samples, and results for the paper
**"When Knowing the Task Means Doing the Task: Decision Transmission in LLM-Based Task-Oriented Semantic Communication"** (under review, *Annals of Telecommunications*).

Authors: Anonymous (for double-blind review)

---

## Overview

Semantic communication transmits only the meaning a receiver needs, rather than the full source data. A common expectation is that telling the transmitter the receiver's *task* improves performance at a given transmission budget. This study tests that expectation empirically and, crucially, asks **how** the gain arises: does the transmitter compress meaning better, or does it quietly solve the task and send the answer?

We compare four encoding strategies (one LLM-free, three LLM-based) under hard token budgets, pass the encoded message through a simulated noisy channel, and let a receiver LLM perform the task using only the received message. We then add an **answer-forbidden ablation** that isolates task-focused compression from answer transmission.

```
Source text ─► Transmitter (encoding strategy × token budget)
            ─► Channel (Hamming(7,4) + BPSK + AWGN, Eb/N0 sweep)
            ─► Receiver LLM (classification / QA)
            ─► Evaluation (accuracy, F1, transmitted bits)
```

### Key finding

At small budgets the task-aware LLM transmitter often stops compressing and instead sends the task answer itself — a behavior we call **decision transmission**. An answer-forbidden ablation shows this effect is **real but strongly task-dependent**: it accounts for roughly half to two-thirds of the task-awareness gain on **SST-2**, a minor share on **AG News** (where the gain is mostly task-focused compression), and essentially none on **SQuAD** (where the gain is query-focused compression, and forbidding the answer does not reduce it). An earlier observational decomposition overstates the role of decision transmission because it is confounded by sample difficulty; the controlled ablation is the more reliable estimate.

### Research questions
| RQ | Question |
|---|---|
| RQ1 | How does task performance change as the token budget decreases, and at what budget does each strategy approach full-text performance? |
| RQ2a | At the same budget, how much does a task-aware transmitter outperform a task-agnostic one? |
| RQ2b | How much of this gain comes from messages that carry the task answer itself (observational analysis)? |
| RQ3 | How does channel noise affect each strategy, and does stronger compression change robustness? |
| RQ4 | When the task-aware transmitter is **forbidden from stating the answer**, how much of the gain remains? (Controlled ablation isolating compression from decision transmission.) |

---

## Experimental design

| Factor | Levels |
|---|---|
| Tasks | AG News (topic, 4 classes), SST-2 (sentiment, 2 classes), SQuAD v1.1 (extractive QA) |
| Samples | 500 per task (fixed random seed 42) |
| Encoding strategies | Truncation, Keywords, Task-agnostic summary, Task-aware summary, **Task-aware (answer-forbidden)** |
| Token budgets | 3, 5, 10, 20, 50 |
| Channel | Hamming(7,4) + BPSK + AWGN, hard-decision decoding |
| Eb/N0 (dB) | 0, 4, 8, 12, 20 |
| Baselines | No message (prior-knowledge baseline), full text (raw UTF-8), full text (zlib) |
| LLM | `gpt-4o-mini`, temperature 0, seed 42 |

Notes
- For SQuAD, the task-aware transmitter also receives the question (query-aware condition).
- SNR is defined as Eb/N0 per information bit.
- Main metric: accuracy for classification, token-level F1 (official SQuAD normalization) for QA.
- The **answer-forbidden** strategy is identical to the task-aware summary but additionally forbids the transmitter from stating or implying the answer; it is used only for the RQ4 ablation.

---

## Repository structure

```
.
├── README.md
├── requirements.txt
├── api_key.txt                   # not included; create locally (see Setup)
├── data/
│   ├── raw/                      # fixed samples (JSON Lines), created by 01
│   └── cache/                    # LLM response cache (SQLite), created by 03/06
├── notebooks/
│   ├── 01_data_prep.ipynb        # download and sample public datasets
│   ├── 02_channel_check.ipynb    # channel simulator validation
│   ├── 03_run_experiment.ipynb   # main experiment (OpenAI API)
│   ├── 04_analysis.ipynb         # RQ1–RQ3 analysis, figures and tables
│   ├── 05_decision_transmission.ipynb  # RQ2b observational message analysis
│   ├── 06_m5_ablation.ipynb      # RQ4 answer-forbidden ablation (OpenAI API)
│   ├── 06_m5_ablation.py         # script version of notebook 06
│   └── M5_ABLATION_README.md     # notes on the RQ4 ablation
└── results/
    ├── results_raw_n500.csv      # per-sample raw results (main experiment)
    ├── results_m5_n500.csv       # per-sample raw results (RQ4 ablation)
    ├── config_n500.json          # experiment configuration
    ├── figures/                  # PNG and PDF (600 dpi)
    └── tables/                   # CSV
```

---

## Setup

Tested with Python 3.11 (Anaconda) on macOS.

```bash
conda create -n semcom python=3.11 -y
conda activate semcom
pip install -r requirements.txt
pip install ipykernel
python -m ipykernel install --user --name semcom --display-name "Python (semcom)"
```

To run the experiment notebooks (03 and 06), create `api_key.txt` in the repository root containing an OpenAI API key. This file is excluded from version control.

---

## How to run

Open the notebooks in Jupyter with the `Python (semcom)` kernel and run them in order.

| Step | Notebook | API calls | Output |
|---|---|---|---|
| 1 | `01_data_prep.ipynb` | None | `data/raw/*.jsonl`, `table01` |
| 2 | `02_channel_check.ipynb` | None | `fig01`–`fig02`, `table02`–`table03` |
| 3 | `03_run_experiment.ipynb` | Yes | `results/results_raw_n500.csv` |
| 4 | `04_analysis.ipynb` | None | `fig03`–`fig07`, `table04`–`table09` |
| 5 | `05_decision_transmission.ipynb` | None | `fig08`–`fig09`, `table10`–`table12` |
| 6 | `06_m5_ablation.ipynb` | Yes* | `results/results_m5_n500.csv`, `fig10`, `table13` |

\* Notebook 06 only calls the API for the new answer-forbidden encodings; the `agnostic` and `task_aware` encodings and all receiver calls that already exist are served from the cache.

### Reproducing the analysis without API calls
`results/results_raw_n500.csv` and `results/results_m5_n500.csv` contain all per-sample outputs. Running `04_analysis.ipynb`, `05_decision_transmission.ipynb`, and the analysis cells of `06_m5_ablation.ipynb` regenerates every figure and table in the paper from these files.

### Resuming and caching
All LLM responses are cached in `data/cache/llm_cache.sqlite`, keyed by model, prompt, and parameters. If a run is interrupted, re-running the notebook resumes from the cache without repeated API charges. If the cache file is provided, the notebooks reproduce the reported results without calling the API.

---

## Outputs

### Figures (`results/figures/`, PNG and PDF, 600 dpi, grayscale)
| File | Content |
|---|---|
| `fig01_ber_check` | Bit error rate vs. Eb/N0 (simulation vs. theory) |
| `fig02_text_channel_check` | Character error rate and zlib decoding success vs. Eb/N0 |
| `fig03_rq1_score_vs_budget` | RQ1: task performance vs. token budget |
| `fig04_rq2_gain_vs_budget` | RQ2a: task-awareness gain vs. budget |
| `fig05_rq2_gain_heatmap` | RQ2a: task-awareness gain by budget and Eb/N0 |
| `fig06_rq3_score_vs_snr_b10` | RQ3: task performance vs. Eb/N0 (budget = 10) |
| `fig07_efficiency_score_vs_bits` | Task performance vs. transmitted channel bits |
| `fig08_decision_transmission_rate` | RQ2b: share of messages carrying the task answer vs. budget |
| `fig09_gain_by_decision_transmission` | RQ2b: task-awareness gain split by answer inclusion |
| `fig10_m5_gain_decomposition` | RQ4: gain split into compression vs. decision components (answer-forbidden ablation) |

### Tables (`results/tables/`, CSV)
| File | Content |
|---|---|
| `table01_dataset_summary` | Sample size and source length |
| `table02_ber_check` | BER validation |
| `table03_text_channel_check` | Text-level channel validation |
| `table04_score_summary` | Mean score by task, strategy, budget, and Eb/N0 |
| `table05_reference_levels` | Full-text and no-message reference levels |
| `table06_rq1_min_budget` | Minimum budget reaching 90% / 95% of full-text performance |
| `table07_rq2_task_awareness_gain` | Paired gain with bootstrap 95% CI, Wilcoxon test, Holm correction |
| `table08_rq3_regression` | Interaction regression (logit / OLS, cluster-robust SE by sample) |
| `table09_semantic_efficiency` | Score per kilobit |
| `table10_decision_transmission_rate` | Share of messages carrying the task answer by strategy and budget |
| `table11_gain_by_decision_transmission` | Paired gain split by answer inclusion, with bootstrap 95% CI |
| `table12_transmitter_vs_receiver_accuracy` | Transmitter-side decision accuracy vs. receiver accuracy |
| `table13_m5_gain_decomposition` | RQ4: gain split into compression and decision components (answer-forbidden ablation) |

---

## Data

All datasets are public and downloaded from Hugging Face in `01_data_prep.ipynb`.

| Dataset | Hugging Face ID | Split used |
|---|---|---|
| AG News | `fancyzhx/ag_news` | test |
| SST-2 | `stanfordnlp/sst2` | validation |
| SQuAD v1.1 | `rajpurkar/squad` | validation |

Please refer to each dataset's original license and terms of use.

---

## Limitations

- LLM outputs may vary slightly across API model snapshots even with temperature 0 and a fixed seed. The cache file and raw results are provided to ensure exact reproducibility of the reported numbers.
- The channel model is a simplified link-level simulation (Hamming(7,4), BPSK, AWGN, hard-decision decoding) and does not reflect practical PHY features such as LDPC/Polar codes, soft-decision decoding, fading, or OFDM.
- Only one LLM (`gpt-4o-mini`) was used for both transmitter and receiver.
- The answer-forbidden ablation relies on instruction-following: a transmitter told not to state the label may still leak a near-synonym, which would bias the compression/decision split. The reported split should be read as approximate, though the task ordering (SST-2 > AG News > SQuAD) is large and robust.
- Tasks have short outputs; whether decision transmission appears for long-output tasks (summarization, generation) is left to future work.

---

## License

Code is released under the MIT License. Datasets follow their original licenses.

## Citation

Citation information will be added after the review process.
