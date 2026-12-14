# The Value of Knowing the Task: Task Awareness in LLM-based Task-Oriented Semantic Communication

This repository contains the code, data samples, and results for the paper
"The Value of Knowing the Task: An Empirical Analysis of Task Awareness in LLM-based Task-Oriented Semantic Communication" (under review).

Authors: Anonymous (for double-blind review)

---

## Overview

Semantic communication transmits only the meaning a receiver needs, rather than the full source data.
This study examines how much a transmitter gains by knowing the receiver's task when an LLM compresses the message.

We compare four encoding strategies (one LLM-free, three LLM-based) under hard token budgets,
pass the encoded message through a simulated noisy channel, and let a receiver LLM perform the task using only the received message.

```
Source text ─► Transmitter (encoding strategy × token budget)
            ─► Channel (Hamming(7,4) + BPSK + AWGN, Eb/N0 sweep)
            ─► Receiver LLM (classification / QA)
            ─► Evaluation (accuracy, F1, transmitted bits)
```

### Research questions
| RQ | Question |
|---|---|
| RQ1 | How does task performance change as the token budget decreases, and where does it drop sharply for each task? |
| RQ2 | At the same budget, how much does a task-aware transmitter outperform a task-agnostic one? |
| RQ3 | Does stronger compression make transmission more vulnerable to channel noise? |

---

## Experimental design

| Factor | Levels |
|---|---|
| Tasks | AG News (topic, 4 classes), SST-2 (sentiment, 2 classes), SQuAD v1.1 (extractive QA) |
| Samples | 500 per task (fixed random seed) |
| Encoding strategies | Truncation, Keywords, Task-agnostic summary, Task-aware summary |
| Token budgets | 3, 5, 10, 20, 50 |
| Channel | Hamming(7,4) + BPSK + AWGN |
| Eb/N0 (dB) | 0, 4, 8, 12, 20 |
| Baselines | No message (prior-knowledge baseline), full text (raw UTF-8), full text (zlib) |
| LLM | `gpt-4o-mini`, temperature 0, seed 42 |

Notes
- For SQuAD, the task-aware transmitter also receives the question (query-aware condition).
- SNR is defined as Eb/N0 per information bit.
- Main metric: accuracy for classification, token-level F1 (official SQuAD normalization) for QA.

---

## Repository structure

```
.
├── README.md
├── requirements.txt
├── api_key.txt                 # not included; create locally (see Setup)
├── data/
│   ├── raw/                    # fixed samples (JSON Lines), created by 01
│   └── cache/                  # LLM response cache (SQLite), created by 03
├── notebooks/
│   ├── 01_data_prep.ipynb      # download and sample public datasets
│   ├── 02_channel_check.ipynb  # channel simulator validation
│   ├── 03_run_experiment.ipynb # main experiment (OpenAI API)
│   └── 04_analysis.ipynb       # RQ1–RQ3 analysis, figures and tables
└── results/
    ├── results_raw_n500.csv    # per-sample raw results
    ├── config_n500.json        # experiment configuration
    ├── figures/                # PNG and PDF (600 dpi)
    └── tables/                 # CSV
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

To run the experiment notebook (03), create `api_key.txt` in the repository root containing an OpenAI API key.
This file is excluded from version control.

---

## How to run

Open the notebooks in Jupyter with the `Python (semcom)` kernel and run them in order.
Each notebook consists of a single cell.

| Step | Notebook | API calls | Output |
|---|---|---|---|
| 1 | `01_data_prep.ipynb` | None | `data/raw/*.jsonl`, `table01` |
| 2 | `02_channel_check.ipynb` | None | `fig01`–`fig02`, `table02`–`table03` |
| 3 | `03_run_experiment.ipynb` | Yes | `results/results_raw_n500.csv` |
| 4 | `04_analysis.ipynb` | None | `fig03`–`fig07`, `table04`–`table09` |
| 5 | `05_decision_transmission.ipynb` | None | `fig08`–`fig09`, `table10`–`table12` |

### Reproducing the analysis without API calls
`results/results_raw_n500.csv` contains all per-sample outputs.
Running `04_analysis.ipynb` alone regenerates every figure and table in the paper.

### Resuming and caching
All LLM responses are cached in `data/cache/llm_cache.sqlite`, keyed by model, prompt, and parameters.
If the run is interrupted, re-running `03` resumes from the cache without repeated API charges.
If the cache file is provided, `03` reproduces the reported results exactly without calling the API.

---

## Outputs

### Figures (`results/figures/`, PNG and PDF, 600 dpi)
| File | Content |
|---|---|
| `fig01_ber_check` | Bit error rate vs. Eb/N0 (simulation vs. theory) |
| `fig02_text_channel_check` | Character error rate and zlib decoding success vs. Eb/N0 |
| `fig03_rq1_score_vs_budget` | RQ1: task performance vs. token budget |
| `fig04_rq2_gain_vs_budget` | RQ2: task-awareness gain vs. budget |
| `fig05_rq2_gain_heatmap` | RQ2: task-awareness gain by budget and Eb/N0 |
| `fig06_rq3_score_vs_snr_b10` | RQ3: task performance vs. Eb/N0 (budget = 10) |
| `fig07_efficiency_score_vs_bits` | Task performance vs. transmitted channel bits |
| `fig08_decision_transmission_rate` | Share of messages carrying the task answer vs. budget |
| `fig09_gain_by_decision_transmission` | Task-awareness gain split by answer inclusion |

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
- The channel model is a simplified link-level simulation (Hamming(7,4), BPSK, AWGN) and does not reflect practical PHY features such as LDPC or OFDM.
- Only one LLM provider was used.

---

## License

Code is released under the MIT License. Datasets follow their original licenses.

## Citation

Citation information will be added after the review process.
