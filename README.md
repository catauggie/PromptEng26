# Prompt Length Trade-offs in Structured Information Extraction with Large Language Models

This repository contains the experimental code, data artifacts, and analysis outputs
associated with the study **“Prompt Length Trade-offs in Structured Information
Extraction with Large Language Models.”** The work examines how prompt verbosity
affects inference cost, semantic stability, and instruction retention in large
language models under a fixed structured extraction task.

The repository is organized to reflect the full experimental pipeline, from dataset
preparation and prompt execution to post-hoc stability analysis and multi-objective
evaluation.

---

## Repository Structure

### Notebooks

- **`Prompting.ipynb`**  
  Executes the main inference experiments. This notebook:
  - loads length-controlled scientific abstracts,
  - constructs six prompt verbosity levels (P1–P6) for a fixed extraction task,
  - runs deterministic inference using a fixed LLM configuration,
  - logs raw model outputs, token usage, latency, and JSON validity,
  - stores per-abstract outputs grouped by prompt level.

- **`Assess.ipynb`**  
  Performs post-hoc semantic stability analysis. This notebook:
  - parses structured JSON outputs,
  - computes prompt-to-prompt semantic change metrics (Prompt Sensitivity Index),
  - detects instruction dropout events,
  - aggregates metrics at both field-level and concatenated-output level.

- **`Stat.ipynb`**  
  Conducts statistical aggregation and visualization. This notebook:
  - computes field-wise volatility measures,
  - constructs empirical distributions (histograms, ECDFs),
  - performs post-hoc multi-objective (Pareto) analysis of inference efficiency,
  - produces publication-ready figures.

---

### Data Files

- **`scopus_lit.csv`**  
  Original bibliographic export containing abstracts and metadata.

- **`filtered.xlsx`**  
  Length-controlled subset of abstracts used in the experiments  
  ($N=530$), selected to minimize confounding effects from input size.

- **`run_summary.xlsx`**  
  Per-inference execution log containing:
  - prompt level,
  - token usage,
  - latency,
  - JSON validity indicators,
  - file paths to raw and parsed outputs.

- **`json_metrics.xlsx`**  
  Field-level JSON parsing outcomes and recovery indicators.

- **`stability_metrics.xlsx`**  
  Prompt sensitivity, instruction dropout, and volatility metrics computed
  per abstract and per prompt transition.

---

### Figures

- **`abs_hist.pdf`**  
  Distribution of abstract lengths after filtering.

- **`pareto.pdf`**  
  Prompt-level Pareto plots showing trade-offs between total token usage,
  inference latency, and JSON validity.

- **`volatility.pdf`**  
  Field-wise volatility distributions across all abstracts.

---

## Experimental Scope

- **Task:** structured information extraction from scientific abstracts  
- **Model:** fixed pretrained large language model, deterministic decoding  
- **Variable of interest:** prompt verbosity (six levels, fixed semantics)  
- **Evaluation:** post-hoc stability, volatility, instruction dropout, and
  multi-objective efficiency analysis  
- **Training:** no fine-tuning, online optimization, or ground-truth supervision

---

## Reproducibility Notes

All inference outputs and intermediate artifacts are stored deterministically.
Each abstract–prompt pair produces a separate JSON output file, enabling
independent verification and downstream analysis. All reported metrics are derived
solely from recorded outputs and do not rely on external annotations.

---
