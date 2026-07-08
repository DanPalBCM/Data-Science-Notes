# Foundations of Data Science, Analytics, and Artificial Intelligence

*A Study Guide and Reference for Students, Analysts, and Practitioners*

**Author:** Daniel Palacios

This book aggregates the material of a sequence of graduate-level courses —
machine learning theory, statistical learning, optimization, deep learning,
probabilistic modeling, data engineering, and the modern frontier of AI — into
a single coherent reference. It is written for undergraduate and graduate
students in computer science, statistics, and data science, and for the interns,
analysts, and early-career practitioners who need one place to look things up.

The goal is not to replace a full course on any single topic, but to provide the
**map**: the vocabulary, the central equations, the intuition behind them, and
enough worked detail to recognize when and why each idea applies.

## Contents

The book is organized into parts:

| Part | Chapters |
|------|----------|
| **I. Mathematical Foundations** | Linear algebra, probability & statistics, calculus, convex analysis, information theory |
| **II. Data Analytics & Preprocessing** | Exploratory data analysis, data cleaning, feature engineering |
| **III. Core ML Theory** | Bias–variance, capacity & VC dimension, generalization bounds, ERM/SRM, curse of dimensionality, No Free Lunch; model evaluation & validation |
| **IV. Classical Algorithms** | Linear/logistic models, trees, ensembles, SVMs & kernels, clustering, PCA/LDA; optimization; probabilistic & Bayesian ML |
| **V. Deep Learning** | MLPs, CNNs, RNNs, transformers, generative models, self-supervised learning |
| **VI. Applied & Special Topics** | Imbalanced data, time series, reinforcement learning, interpretability, fairness, uncertainty, scaling; ML engineering / MLOps |
| **VII. Frontier AI** | LLMs, scaling laws, RLHF/DPO, RAG, agents, diffusion, multimodal models, MoE, safety & governance |
| **Appendix** | Worked problems |

## Building the PDF

The book uses only standard LaTeX packages (TeX Live / MiKTeX / Overleaf).

```bash
# With latexmk (recommended)
latexmk -pdf main.tex

# Or manually (run twice for cross-references and the table of contents)
pdflatex main.tex
pdflatex main.tex
```

The easiest path is to upload the project to [Overleaf](https://overleaf.com) and
compile with the default `pdfLaTeX` engine.

## Repository structure

```
.
├── main.tex              # Master file: preamble + \input of each chapter
├── chapters/             # One .tex file per chapter
│   ├── 00_preface.tex
│   ├── 01_math_foundations.tex
│   ├── 02_data_analytics.tex
│   ├── 03_data_preprocessing.tex
│   ├── 04_core_ml_theory.tex
│   ├── 05_model_evaluation.tex
│   ├── 06_classical_ml.tex
│   ├── 07_optimization.tex
│   ├── 08_probabilistic_bayesian.tex
│   ├── 09_deep_learning.tex
│   ├── 10_special_topics.tex
│   ├── 11_engineering.tex
│   ├── 12_frontier_ai.tex
│   └── 13_problems.tex
├── figures/              # Figures (add your own; the text is figure-optional)
├── README.md
└── .gitignore
```

## Contributing

Corrections, clarifications, and additional topics are welcome. Please open an
issue or a pull request. Because AI moves quickly, the frontier chapter (Part
VII) is intended as a living document; updates that keep it current are
especially appreciated.

## License

Released under the [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)
license. You may share and adapt the material with attribution.
