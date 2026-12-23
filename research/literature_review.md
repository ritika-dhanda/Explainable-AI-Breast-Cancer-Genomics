# Literature Review

## Explainable AI for Breast Cancer Classification and Gene Expression-Based Subtype Analysis

### 1. Introduction

Artificial Intelligence (AI) and Machine Learning (ML) have become important computational tools in biomedical research. Their ability to identify patterns in complex datasets makes them useful for disease classification, biological data analysis and predictive modelling.

Breast cancer is a heterogeneous disease with different morphological and molecular characteristics. Machine learning provides an opportunity to investigate these characteristics through diagnostic measurements and gene expression data.

This project explores traditional machine learning, explainable AI and biological sequence analysis using publicly available datasets.

### 2. Machine Learning in Breast Cancer Classification

The Wisconsin Diagnostic Breast Cancer (WDBC) dataset introduced by Wolberg et al. (1993) provides a widely used benchmark for binary classification of breast tumours.

The dataset contains 569 samples and 30 numerical features derived from digitized images of fine needle aspirates. These features describe properties of cell nuclei, including radius, texture, perimeter, area and concavity.

Machine learning algorithms such as Logistic Regression, Support Vector Machines, Random Forest, Decision Trees and Gradient Boosting can be applied to distinguish benign and malignant samples.

The present project compares multiple classification algorithms and investigates the effect of hyperparameter optimization on predictive performance.

### 3. Explainable Artificial Intelligence

Although machine learning models can achieve high predictive performance, understanding the reasoning behind their predictions remains an important challenge.

Lundberg and Lee (2017) introduced SHAP (SHapley Additive exPlanations), a framework based on cooperative game theory that attributes individual model predictions to their input features.

In biomedical applications, feature attribution can help researchers understand which measurements influence model predictions. However, model explanations do not establish biological causation or clinical validity.

This project incorporates SHAP and permutation importance to investigate the features influencing breast cancer classification.

### 4. Gene Expression and Breast Cancer Subtypes

Gene expression analysis provides a computational approach to studying molecular differences between biological samples.

Gruosso et al. (2016) investigated oxidative stress, DNA repair mechanisms and chemotherapy sensitivity in breast cancer. Their associated dataset, GSE45827, is publicly available through the NCBI Gene Expression Omnibus.

The dataset contains 155 samples, including:

- 41 triple-negative breast tumour samples, labelled Basal in the dataset.
- 30 HER2 tumour samples.
- 29 Luminal A tumour samples.
- 30 Luminal B tumour samples.
- 11 normal tissue samples.
- 14 cell line samples.

Gene expression measurements were obtained using the Affymetrix Human Genome U133 Plus 2.0 microarray platform (GPL570).

The present project uses the 130 labelled tumour samples to investigate four-class breast cancer subtype classification.

It is important to distinguish microarray-based gene expression analysis from genome sequencing, as the two technologies measure different aspects of biological information.

### 5. High-Dimensional Data and Feature Selection

Gene expression datasets frequently contain a large number of measured features relative to the available number of samples. This creates challenges related to computational complexity, overfitting and model generalization.

Feature selection and dimensionality reduction can help address these challenges.

This project investigates:

- Variance-based feature filtering.
- ANOVA-based feature selection.
- Principal Component Analysis (PCA).
- Statistical feature ranking.
- Multiple hypothesis testing correction.
- Probe-to-gene annotation.

These techniques are used to explore informative expression patterns and reduce the dimensionality of the classification problem.

Selected features are treated as exploratory candidates rather than clinically validated biomarkers.

### 6. Batch Effects in Genomic Data

Leek et al. (2010) discussed the substantial influence of batch effects on high-throughput biological data.

Batch effects arise when technical differences in experimental processing influence measured biological variables. When experimental batches are associated with the target classes, classification models may learn technical patterns in addition to biological characteristics.

This project investigates the relationship between breast cancer subtypes and experimental batches.

An additional Leave-One-Group-Out validation experiment is performed to examine model performance when individual experimental batches are excluded from training.

This evaluation provides an exploratory assessment of robustness but cannot completely eliminate confounding between subtype and batch.

### 7. DNA Sequence Analysis Using Machine Learning

Biological sequences can be represented computationally using techniques adapted from Natural Language Processing.

K-mer tokenization divides DNA sequences into shorter nucleotide subsequences. Bag of Words and TF-IDF can then be used to construct numerical feature representations.

Position-aware encoding provides an alternative representation that preserves nucleotide positions.

The Molecular Biology Splice-junction Gene Sequences dataset from the UCI Machine Learning Repository contains 3,190 primate DNA sequences and supports classification into exon-intron boundaries, intron-exon boundaries and non-junction sequences.

This project includes a supplementary experiment comparing k-mer-based representations and position-aware encoding for splice-junction classification.

This experiment is independent of the breast cancer datasets and demonstrates the broader application of machine learning to biological sequence data.

### 8. Research Motivation

The motivation behind this project is to explore predictive performance, model interpretability and methodological reliability in biomedical machine learning.

The project integrates:

- Traditional machine learning for diagnostic classification.
- Explainable AI for model interpretation.
- Gene expression-based subtype classification.
- Feature selection for high-dimensional biological data.
- Batch-aware model evaluation.
- Supplementary DNA sequence classification.

Rather than proposing a novel algorithm, the project provides an exploratory implementation and evaluation of established computational techniques.

### 9. Conclusion

Existing research demonstrates the relevance of machine learning and computational analysis in biomedical applications. However, predictive accuracy alone is insufficient to establish model reliability.

Interpretability, appropriate validation, data quality and awareness of experimental confounding are equally important.

This literature review provides the academic foundation for the experiments conducted in this project.

### 10. References

1. Wolberg, W., Mangasarian, O., Street, N., & Street, W. (1993). Breast Cancer Wisconsin (Diagnostic). UCI Machine Learning Repository.  
   https://doi.org/10.24432/C5DW2B

2. Lundberg, S. M., & Lee, S. I. (2017). A Unified Approach to Interpreting Model Predictions. Advances in Neural Information Processing Systems, 30.  
   https://arxiv.org/abs/1705.07874

3. Gruosso, T., et al. (2016). Chronic oxidative stress promotes H2AX protein degradation and enhances chemosensitivity in breast cancer patients. EMBO Molecular Medicine, 8(5), 527–549.  
   https://doi.org/10.15252/emmm.201505891

4. NCBI Gene Expression Omnibus. Expression data from Breast cancer subtypes. GEO Accession GSE45827.  
   https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE45827

5. Leek, J. T., et al. (2010). Tackling the widespread and critical impact of batch effects in high-throughput data. Nature Reviews Genetics, 11, 733–739.  
   https://doi.org/10.1038/nrg2825

6. Molecular Biology (Splice-junction Gene Sequences). (1991). UCI Machine Learning Repository.  
   https://doi.org/10.24432/C5M888