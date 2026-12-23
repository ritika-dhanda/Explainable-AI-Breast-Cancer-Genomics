# Explainable AI for Breast Cancer Classification and Gene Expression-Based Subtype Analysis

## Overview

This project explores the application of Machine Learning, Explainable Artificial Intelligence and computational biology techniques to biomedical data.

The primary focus is breast cancer diagnostic classification and gene expression-based molecular subtype classification. A supplementary DNA sequence classification experiment explores the application of machine learning to biological sequences.

The project emphasizes predictive performance, model interpretability, feature selection and research methodology.

## Research Objectives

- Compare traditional machine learning algorithms for breast cancer classification.
- Interpret model predictions using Explainable AI.
- Investigate high-dimensional gene expression data.
- Identify informative gene expression features.
- Examine the impact of experimental batch effects on model performance.
- Explore computational representations of DNA sequences.

## Datasets

| Dataset | Samples | Features | Task |
|---|---:|---:|---|
| Wisconsin Diagnostic Breast Cancer | 569 | 30 | Binary classification |
| GSE45827 | 155 (130 labelled tumour samples used) | 29,873 | Subtype classification |
| UCI Splice-junction Gene Sequences | 3,190 before cleaning | 60 nucleotide positions | DNA classification |

### Dataset Sources

- [Wisconsin Diagnostic Breast Cancer Dataset](https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic)
- [NCBI GEO – GSE45827](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE45827)
- [UCI Molecular Biology Splice-junction Gene Sequences](https://archive.ics.uci.edu/dataset/69/molecular+biology+splice+junction+gene+sequences)

## Project Modules

### 1. Breast Cancer Diagnostic Classification

Classification of benign and malignant breast tumour samples using numerical diagnostic features.

Algorithms investigated:

- Logistic Regression
- Support Vector Machine
- Random Forest
- Gradient Boosting
- K-Nearest Neighbours
- Decision Tree

The experiment includes exploratory data analysis, hyperparameter optimization and held-out test evaluation.

### 2. Explainable Artificial Intelligence

Model interpretation using:

- SHAP feature attribution
- Permutation importance
- Global and individual prediction analysis

The objective is to investigate which diagnostic features influence model predictions.

### 3. Gene Expression-Based Subtype Classification

Classification of four breast cancer subtypes:

- Basal
- Her2
- Luminal A
- Luminal B

The experiment uses microarray-based gene expression data and incorporates:

- Variance-based feature filtering
- ANOVA feature selection
- Principal Component Analysis
- Hyperparameter optimization
- Statistical feature ranking
- Multiple hypothesis testing correction
- Probe-to-gene annotation

The final Logistic Regression pipeline selects 25 probe features from 29,873 input features.

### 4. Batch-Aware Validation

The initial genomic classification experiment achieved 100% accuracy on 26 held-out samples.

Further investigation revealed confounding between experimental batches and cancer subtypes.

Leave-One-Group-Out cross-validation was performed across eight experimental batches to investigate model robustness.

The reduction in performance highlights the importance of validation strategies in biomedical machine learning.

### 5. DNA Sequence Classification

A supplementary computational biology experiment investigating:

- K-mer tokenization
- Bag of Words
- TF-IDF
- Position-aware nucleotide encoding
- Hamming distance-based similarity grouping
- Group-aware cross-validation

Position-Aware Logistic Regression was selected for the final evaluation.

This experiment is independent of the breast cancer datasets.

## Experimental Results

| Experiment | Accuracy | F1 Score |
|---|---:|---:|
| Breast cancer diagnostic classification | 96.49% | 95.00% |
| Genomic subtype classification | 100.00% | 100.00% |
| Batch-aware genomic validation | 94.25% | 90.49% |
| DNA splice-junction classification | 93.84% | 92.93% |

The diagnostic experiment reports positive-class F1. The genomic and DNA experiments report macro F1.

Batch-aware results represent equally weighted averages across eight held-out batches.

The experiments involve different datasets and evaluation strategies and are not directly comparable.

### Diagnostic Classification Performance

| Metric | Result |
|---|---:|
| Accuracy | 96.49% |
| Precision | 100.00% |
| Sensitivity | 90.48% |
| Specificity | 100.00% |
| F1 Score | 95.00% |
| ROC-AUC | 0.9931 |

### Key Research Observation

Genomic classification performance decreased from 100% accuracy under the initial stratified evaluation to 94.25% mean accuracy under batch-aware validation.

This suggests that conventional random splitting may provide optimistic performance estimates when experimental batch information is associated with target classes.

The batch-aware experiment remains exploratory because previously selected hyperparameters were retained.

## Technology Stack

| Category | Technologies |
|---|---|
| Programming | Python |
| Data Analysis | NumPy, Pandas |
| Machine Learning | Scikit-learn |
| Explainable AI | SHAP |
| Bioinformatics | GEOparse, Biopython |
| Statistical Analysis | SciPy, Statsmodels |
| Visualization | Matplotlib, Seaborn |
| Development | Jupyter Notebook, VS Code |
| Model Persistence | Joblib |

## Project Structure

```
Explainable-AI-Breast-Cancer-Genomics/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   ├── 01_exploratory_data_analysis.ipynb
│   ├── 02_machine_learning.ipynb
│   ├── 03_explainable_ai.ipynb
│   ├── 04_genomic_analysis.ipynb
│   ├── 06_dna_sequence_analysis.ipynb
│   └── 07_final_validation.ipynb
│
├── models/
│   ├── breast_cancer_model.pkl
│   └── genomic_subtype_model.pkl
│
├── results/
│   ├── figures/
│   └── metrics/
│
├── research/
│   ├── literature_review.md
│   ├── methodology.md
│   └── findings.md
│
├── src/
├── requirements.txt
├── .gitignore
└── README.md
```

## Installation

Clone the repository:

```bash
git clone https://github.com/ritika-dhanda/Explainable-AI-Breast-Cancer-Genomics.git
cd Explainable-AI-Breast-Cancer-Genomics
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate the virtual environment on Windows:

```bash
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Execute the notebooks in numerical order using the project environment.

Some datasets may need to be downloaded or regenerated using the data acquisition steps in the notebooks.

## Research Documentation

- [Literature Review](research/literature_review.md)
- [Research Methodology](research/methodology.md)
- [Research Findings and Discussion](research/findings.md)

## Research Limitations

- Limited genomic sample size.
- Confounding between experimental batches and cancer subtypes.
- Lack of independent external dataset validation.
- Potential biological dependencies between samples.
- Previously selected hyperparameters used during batch-aware validation.
- Selected features represent exploratory associations rather than validated biomarkers.

## Future Scope

- Independent genomic dataset validation.
- Nested batch-aware cross-validation.
- Investigation of batch correction techniques.
- Biological validation of selected expression features.
- Advanced biological sequence representations.

## Disclaimer

This project is intended for educational and exploratory research purposes.

The implemented models are not intended for clinical diagnosis, treatment recommendations or medical decision-making.

The project uses microarray-based gene expression data rather than raw genome sequencing data.

## Author

**Ritika Dhanda**

B.Tech — Computer Science and Engineering

Research Interests: Artificial Intelligence, Machine Learning, Explainable AI and Computational Biology.

GitHub: [ritika-dhanda](https://github.com/ritika-dhanda)