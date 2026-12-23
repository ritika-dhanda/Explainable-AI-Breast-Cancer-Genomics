# Research Findings and Discussion

## Explainable AI for Breast Cancer Classification and Gene Expression-Based Subtype Analysis

### 1. Overview

This project investigated the application of machine learning and explainable artificial intelligence to biomedical data through three independent experiments:

- Breast cancer diagnostic classification.
- Gene expression-based breast cancer subtype classification.
- Supplementary DNA splice-junction classification.

The experiments focused on predictive performance, feature interpretation and methodological reliability.

### 2. Breast Cancer Diagnostic Classification

#### 2.1 Baseline and Optimized Model Performance

Six machine learning algorithms were evaluated before and after hyperparameter optimization.

| Model | Baseline F1 | Tuned F1 |
|---|---:|---:|
| Logistic Regression | 96.40% | 96.40% |
| Support Vector Machine | 96.10% | 96.74% |
| Gradient Boosting | 95.53% | 96.74% |
| Random Forest | 95.19% | 95.53% |
| K-Nearest Neighbours | 95.10% | 96.33% |
| Decision Tree | 89.62% | 89.62% |
![alt text](image-3.png)
Gradient Boosting and Support Vector Machine achieved nearly identical optimized F1 scores.

K-Nearest Neighbours showed the largest improvement following hyperparameter optimization, closely followed by Gradient Boosting.

These findings indicate that hyperparameter optimization can improve predictive performance, although its effectiveness varies across algorithms.

#### 2.2 Final Test Performance

The final diagnostic classification model achieved the following results on 114 held-out samples:

| Metric | Result |
|---|---:|
| Accuracy | 96.49% |
| Precision | 100.00% |
| Sensitivity | 90.48% |
| Specificity | 100.00% |
| F1 Score | 95.00% |
| ROC-AUC | 0.9931 |
![alt text](image-4.png)
The reported metrics correspond to the following confusion matrix:

| Actual / Predicted | Benign | Malignant |
|---|---:|---:|
| Benign | 72 | 0 |
| Malignant | 4 | 38 |
![alt text](image-5.png)
The model correctly classified 110 out of 114 test samples.

Although no benign samples were incorrectly classified as malignant, four malignant samples were incorrectly classified as benign.

This observation highlights the importance of sensitivity in medical classification problems. High overall accuracy does not necessarily indicate that a model is suitable for clinical use.

### 3. Explainable AI Findings

SHAP and permutation importance were used to investigate the contribution of diagnostic features to model predictions.

The analysis provides a framework for understanding how individual measurements influence classification decisions.

Explainable AI complements conventional performance metrics by providing information about model behaviour.

However, feature importance represents predictive associations learned by the model. It does not establish biological causation or clinical significance.

### 4. Gene Expression-Based Subtype Classification

#### 4.1 Dimensionality Reduction

The original processed gene expression matrix contained 155 samples and 29,873 probe features.

A total of 130 labelled tumour samples were included in the classification experiment.

The optimized Logistic Regression pipeline selected 25 probe features following variance-based filtering and feature selection.

This substantial reduction in dimensionality demonstrates the practical application of feature selection to high-dimensional biological datasets.

#### 4.2 Initial Classification Results

The genomic model was evaluated using a stratified 80:20 train-test split.

| Metric | Result |
|---|---:|
| Accuracy | 100.00% |
| Balanced Accuracy | 100.00% |
| Macro Precision | 100.00% |
| Macro Recall | 100.00% |
| Macro F1 | 100.00% |
![alt text](image-6.png)
All 26 held-out test samples were correctly classified.

However, the perfect classification performance motivated further investigation into potential experimental confounding.

#### 4.3 Statistical and Biological Analysis

ANOVA-based feature ranking, multiple hypothesis testing correction and probe-to-gene annotation were performed to investigate potentially informative expression features.

The selected features provide candidates for further biological investigation.

These associations should not be interpreted as clinically validated biomarkers without independent experimental and biological validation.

### 5. Batch Effects and Model Robustness

#### 5.1 Identification of Batch Confounding

Analysis of the sample metadata revealed a relationship between cancer subtypes and experimental batches.

| Cancer Subtype | Experimental Batches |
|---|---|
| Basal | 8, 9, 10 |
| Her2 | 8, 9, 10 |
| Luminal A | 1, 2, 3, 4, 5 |
| Luminal B | 1, 2, 3, 4, 5 |
![alt text](image-7.png)
The Basal and Her2 samples were processed in different batch sets from the Luminal A and Luminal B samples.

This introduces a risk that the classification model may learn experimental batch-related patterns alongside biological differences.

#### 5.2 Leave-One-Batch-Out Validation

An additional validation experiment was conducted using Leave-One-Group-Out cross-validation across eight experimental batches.

| Held-out Batch | Test Samples | Accuracy | Macro F1 |
|---|---:|---:|---:|
| 1 | 10 | 100.00% | 100.00% |
| 2 | 13 | 100.00% | 100.00% |
| 3 | 13 | 100.00% | 100.00% |
| 4 | 12 | 91.67% | 61.90% |
| 5 | 11 | 90.91% | 90.91% |
| 8 | 22 | 100.00% | 100.00% |
| 9 | 40 | 82.50% | 82.22% |
| 10 | 9 | 88.89% | 88.89% |
![alt text](image-8.png)
The mean performance across the eight held-out batches was:

- Mean batch accuracy: 94.25%.
- Mean batch macro F1: 90.49%.

Each batch was assigned equal weight when calculating the mean scores.

#### 5.3 Comparison of Validation Strategies

| Validation Strategy | Accuracy | Macro F1 |
|---|---:|---:|
| Stratified train-test split | 100.00% | 100.00% |
| Leave-One-Batch-Out validation | 94.25% | 90.49% |
| Reduction | 5.75 percentage points | 9.51 percentage points |
![alt text](image-9.png)
The reduction in performance suggests that the original stratified evaluation may have provided an optimistic estimate of model generalization.

Batch-aware validation provides additional information about model robustness when evaluated on previously unseen experimental batches.

However, the experiment retained previously selected hyperparameters and cannot fully separate biological differences from experimental batch effects.

Additionally, individual held-out batches contain only subsets of the four target classes. The batch-level macro F1 scores must therefore be interpreted in the context of their respective class distributions.

The results represent an exploratory robustness assessment rather than independent external validation.

### 6. DNA Splice-Junction Classification

#### 6.1 Sequence Representation

K-mer-based representations and position-aware nucleotide encoding were investigated for biological sequence classification.

Bag of Words and TF-IDF were used to represent nucleotide subsequences, while position-aware encoding preserved the original sequence positions.

#### 6.2 Final Model Performance

Position-Aware Logistic Regression achieved the highest cross-validation performance among the evaluated approaches and was selected for final testing.

| Metric | Result |
|---|---:|
| Accuracy | 93.84% |
| Macro Precision | 92.40% |
| Macro Recall | 93.51% |
| Macro F1 | 92.93% |
![alt text](image-10.png)
The selection of a position-aware model suggests that retaining nucleotide positions is useful for this splice-junction classification task.

This observation is consistent with the importance of positional sequence patterns in identifying biological splice sites.

The experiment demonstrates the potential application of established machine learning techniques to biological sequence analysis.

It is a supplementary experiment and is independent of the breast cancer datasets.

### 7. Overall Experimental Results

| Experiment | Accuracy | F1 Score |
|---|---:|---:|
| Breast cancer diagnostic classification | 96.49% | 95.00% |
| Genomic subtype classification | 100.00% | 100.00% |
| Batch-aware genomic validation | 94.25% | 90.49% |
| DNA splice-junction classification | 93.84% | 92.93% |
![alt text](image-11.png)
The diagnostic experiment reports positive-class F1, while the genomic and DNA experiments report macro F1.

The batch-aware results represent equally weighted averages across held-out batches.

These experiments involve different datasets, classification tasks and evaluation strategies. Their scores should not be interpreted as a direct comparison of model superiority.

### 8. Key Research Observations

The main observations from this project are:

- Traditional machine learning algorithms can achieve strong performance on structured diagnostic datasets.
- Hyperparameter optimization can improve model performance.
- Explainable AI provides additional insight into model predictions.
- Feature selection is useful for high-dimensional gene expression data.
- High predictive accuracy alone does not guarantee reliable generalization.
- Experimental batch information is important when evaluating biological datasets.
- Position-aware representations can be effective for biological sequence classification.

### 9. Research Limitations

#### 9.1 Limited Sample Size

The genomic classification experiment used only 130 labelled tumour samples despite having 29,873 input probe features.

This creates a risk of overfitting and limits the strength of generalization claims.

#### 9.2 Experimental Batch Confounding

Cancer subtypes were associated with different experimental batch sets.

Although batch-aware validation was performed, biological and technical effects could not be fully disentangled.

#### 9.3 Hyperparameter Selection

The batch-aware experiment retained hyperparameters selected during the original model optimization.

Nested batch-aware cross-validation would provide a more rigorous evaluation.

#### 9.4 Biological Independence

The extracted biological identifiers were unique, and no overlapping sample indices were detected between the training and testing subsets.

However, independent patient origins were not established through additional source verification.

#### 9.5 External Validation

The models were not evaluated using independent external datasets.

Their generalization to other populations, laboratories or experimental platforms remains uncertain.

#### 9.6 Biological Interpretation

Selected gene expression features and model explanations represent exploratory associations.

Additional biological and experimental validation is required before drawing conclusions regarding biomarkers or disease mechanisms.

#### 9.7 DNA Sequence Dependencies

Similarity-based grouping reduces potential leakage between highly similar DNA sequences but does not eliminate all possible biological dependencies.

### 10. Future Research Directions

Potential extensions of this work include:

- Validation using independent breast cancer datasets.
- Nested batch-aware cross-validation.
- Investigation of batch correction methods.
- Biological validation of selected expression features.
- Integration of multiple biological data sources.
- Exploration of advanced DNA sequence representations.
- Investigation of deep learning approaches when sufficient training data are available.

These directions provide opportunities for further interdisciplinary research in artificial intelligence and computational biology.

### 11. Conclusion

This project demonstrates the application of machine learning, explainable artificial intelligence and computational techniques to biomedical data.

The experiments produced promising classification results while highlighting the importance of appropriate validation and awareness of experimental limitations.

A particularly important observation was the reduction in genomic classification performance following batch-aware evaluation, demonstrating why predictive accuracy should be interpreted alongside dataset characteristics and experimental design.

The project provides a foundation for further research in artificial intelligence, bioinformatics and computational biology.

All findings are exploratory and intended for educational and research purposes rather than clinical diagnosis or medical decision-making.