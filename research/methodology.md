# Research Methodology

## Explainable AI for Breast Cancer Classification and Gene Expression-Based Subtype Analysis

### 1. Research Objectives

The primary objective of this project is to investigate the application of machine learning and explainable artificial intelligence to biomedical data.

The specific objectives are:

- Compare machine learning algorithms for breast cancer diagnostic classification.
- Investigate the impact of hyperparameter optimization.
- Interpret model predictions using explainable AI techniques.
- Explore high-dimensional gene expression data for breast cancer subtype classification.
- Investigate the influence of experimental batch effects on model performance.
- Explore machine learning representations for biological DNA sequences.

### 2. Research Workflow

The project is divided into three independent experimental modules:

1. Breast cancer diagnostic classification and explainable AI.
2. Gene expression-based breast cancer subtype classification.
3. Supplementary DNA splice-junction classification.

Each experiment follows a structured workflow involving data acquisition, exploratory analysis, preprocessing, feature representation, model selection, evaluation and interpretation.

### 3. Dataset Description

| Dataset | Original Samples | Input Features | Classification Task |
|---|---:|---:|---|
| Wisconsin Diagnostic Breast Cancer | 569 | 30 | Binary classification |
| GSE45827 | 155 | 29,873 processed probe features | Four-class classification |
| UCI Splice-junction Gene Sequences | 3,190 | 60 nucleotide positions | Three-class classification |
![alt text](image-2.png)
The datasets were obtained from publicly available repositories.

#### 3.1 Wisconsin Diagnostic Breast Cancer Dataset

The dataset contains numerical measurements describing cell nuclei extracted from digitized fine needle aspirate images.

The target classes are:

- Benign: 357 samples.
- Malignant: 212 samples.

The target labels were encoded as 0 for benign and 1 for malignant.

#### 3.2 Gene Expression Dataset

The GSE45827 dataset was obtained from the NCBI Gene Expression Omnibus using GEOparse.

The dataset is based on the Affymetrix Human Genome U133 Plus 2.0 microarray platform (GPL570).

The processed expression matrix contains 155 samples and 29,873 probe features.

Only the 130 samples belonging to the four target tumour subtypes were included in classification.

| Subtype | Samples |
|---|---:|
| Basal | 41 |
| Her2 | 30 |
| Luminal A | 29 |
| Luminal B | 30 |
| Total | 130 |
![alt text](image-1.png)
#### 3.3 DNA Sequence Dataset

The Molecular Biology Splice-junction Gene Sequences dataset was obtained from the UCI Machine Learning Repository.

Each sequence contains 60 nucleotide positions.

The classification categories are:

- EI: Exon-intron boundary.
- IE: Intron-exon boundary.
- N: Non-junction sequence.

This dataset is used as an independent supplementary experiment and is not specific to breast cancer.

### 4. Experiment I: Breast Cancer Diagnostic Classification

#### 4.1 Exploratory Data Analysis

Exploratory analysis was conducted to understand the dataset structure, class distribution, feature distributions, correlations and potential data quality issues.

No missing values were identified in the diagnostic dataset.

#### 4.2 Data Partitioning

The dataset was divided into training and testing subsets using an 80:20 stratified split.

- Training samples: 455.
- Testing samples: 114.

Stratification was used to preserve the approximate class distribution.

#### 4.3 Machine Learning Algorithms

The following classification algorithms were investigated:

- Logistic Regression.
- Support Vector Machine.
- K-Nearest Neighbours.
- Decision Tree.
- Random Forest.
- Gradient Boosting.

Baseline model performance was compared with performance following hyperparameter optimization.

#### 4.4 Model Evaluation

The diagnostic classification models were evaluated using:

- Accuracy.
- Precision.
- Sensitivity.
- Specificity.
- F1 score.
- ROC-AUC.
- Confusion matrix.

Sensitivity was considered particularly important because it measures the proportion of malignant samples correctly identified by the model.

### 5. Explainable Artificial Intelligence

Explainable AI techniques were incorporated to investigate the features influencing model predictions.

#### 5.1 SHAP

SHapley Additive exPlanations (SHAP) was used to estimate feature contributions to model predictions.

The analysis explored global feature importance and the influence of individual features on predictions.

#### 5.2 Permutation Importance

Permutation importance was used to investigate how model performance changes when individual feature values are randomly shuffled.

This provides an additional perspective on feature relevance.

Model explanations are interpreted as predictive associations rather than evidence of biological causation.

### 6. Experiment II: Genomic Subtype Classification

#### 6.1 Data Acquisition and Preprocessing

Gene expression measurements and sample metadata were extracted using GEOparse.

The processed data were examined for:

- Missing values.
- Duplicate sample identifiers.
- Cancer subtype labels.
- Biological identifiers.
- Experimental batch information.

The classification experiment was restricted to the four labelled tumour subtypes.

#### 6.2 Dimensionality Reduction and Feature Selection

The high-dimensional nature of gene expression data creates a risk of overfitting.

The following techniques were investigated:

- VarianceThreshold for removing constant features.
- SelectKBest for selecting informative features.
- ANOVA-based feature scoring.
- Principal Component Analysis for dimensionality reduction.
- StandardScaler for feature standardization.

#### 6.3 Training and Testing Strategy

The 130 labelled samples were divided using an 80:20 stratified train-test split with random state 42.

| Subtype | Training | Testing |
|---|---:|---:|
| Basal | 33 | 8 |
| Her2 | 24 | 6 |
| Luminal A | 23 | 6 |
| Luminal B | 24 | 6 |
| Total | 104 | 26 |

![alt text](image.png)

No overlapping sample indices were identified between the training and testing subsets.

#### 6.4 Hyperparameter Optimization

GridSearchCV was used for hyperparameter optimization with five-fold stratified cross-validation.

Macro F1 was selected as the optimization metric to give equal importance to each cancer subtype.

A total of 20 hyperparameter combinations were evaluated through 100 cross-validation fits.

Hyperparameter optimization was performed using training data.

#### 6.5 Final Genomic Model

The selected model was a Logistic Regression pipeline consisting of:

1. VarianceThreshold.
2. SelectKBest with k = 25.
3. StandardScaler.
4. Logistic Regression with C = 10 and max_iter = 3000.

The pipeline reduces the original 29,873 probe features to 25 selected features for classification.

#### 6.6 Statistical and Biological Feature Analysis

Statistical feature ranking was conducted using ANOVA F-scores.

The Benjamini-Hochberg procedure was used to address multiple hypothesis testing.

Probe identifiers were mapped to gene annotations using the GPL570 platform information.

Selected expression features were investigated for potential biological relevance to breast cancer.

The resulting associations are exploratory and do not constitute validated biomarkers.

### 7. Batch-Aware Genomic Validation

The relationship between cancer subtypes and experimental batches was investigated to assess potential confounding.

The analysis revealed that:

- Basal and Her2 samples were associated with batches 8, 9 and 10.
- Luminal A and Luminal B samples were associated with batches 1, 2, 3, 4 and 5.

This separation introduces a risk that classification models may learn experimental batch-related patterns alongside biological differences.

Leave-One-Group-Out cross-validation was therefore performed across eight experimental batches.

For each iteration:

1. One experimental batch was reserved for testing.
2. The remaining batches were used for training.
3. The selected genomic pipeline was refitted.
4. Predictions were generated for the held-out batch.
5. Accuracy and macro F1 were calculated.

Mean performance was calculated by assigning equal weight to each held-out batch.

Previously selected hyperparameters were retained, making this an exploratory robustness assessment rather than fully independent nested cross-validation.

### 8. Experiment III: DNA Sequence Classification

#### 8.1 Sequence Preprocessing

DNA sequences were standardized and examined for:

- Sequence length.
- Missing values.
- Duplicate sequences.
- Conflicting sequence labels.
- Ambiguous nucleotide symbols.
- GC content.

Duplicate sequences were removed and conflicting sequence labels were excluded where identified.

#### 8.2 Similarity-Based Grouping

Sequence similarity was investigated using Hamming distance.

Sequences with at least 90% aligned character identity were connected into similarity groups.

Group-aware stratified splitting and cross-validation were used to reduce potential leakage between highly similar sequences.

This approach does not eliminate all possible biological dependencies.

#### 8.3 Feature Representation

The following sequence representation techniques were investigated:

- K-mer tokenization.
- Bag of Words.
- TF-IDF.
- Position-aware nucleotide encoding.

K-mer sizes from 2 to 6 were evaluated.

Position-aware encoding preserved the original nucleotide positions, with an additional category for ambiguous nucleotide symbols.

#### 8.4 Model Comparison

The investigated classification approaches included:

- Dummy baseline classifier.
- Multinomial Naive Bayes.
- Logistic Regression.
- Linear Support Vector Machine.
- Position-Aware Logistic Regression.

Models were compared using group-aware cross-validation.

Position-Aware Logistic Regression was selected based on cross-validation performance and subsequently evaluated on the held-out test subset.

### 9. Evaluation Metrics

Accuracy measures the proportion of correctly classified samples.

Precision measures the proportion of positive predictions that are correct.

Recall measures the proportion of actual positive samples that are correctly identified.

Specificity measures the proportion of actual negative samples that are correctly identified.

F1 score represents the harmonic mean of precision and recall.

Macro F1 calculates the F1 score independently for each class and assigns equal importance to all classes.

ROC-AUC evaluates the ability of a binary classifier to distinguish between positive and negative classes across classification thresholds.

The diagnostic experiment reports positive-class metrics, while the genomic and DNA experiments use macro-averaged multiclass metrics.

### 10. Tools and Technologies

The project was implemented using:

- Python.
- Jupyter Notebook.
- Visual Studio Code.
- NumPy.
- Pandas.
- Scikit-learn.
- Matplotlib.
- Seaborn.
- SHAP.
- GEOparse.
- Biopython.
- SciPy.
- Statsmodels.
- Joblib.

### 11. Reproducibility

Reproducibility was supported through:

- Fixed random states in key experimental procedures.
- Documented preprocessing and evaluation workflows.
- Scikit-learn pipelines.
- Saved diagnostic and genomic models.
- Exported experimental metrics.
- Saved visualizations.
- Publicly available datasets.

The saved diagnostic and genomic models were successfully reloaded during final project validation.

### 12. Methodological Limitations

The following limitations should be considered when interpreting the experiments:

- Limited genomic sample size relative to the number of measured features.
- Confounding between experimental batches and cancer subtypes.
- Previously selected hyperparameters used during batch-aware validation.
- Lack of independent external dataset validation.
- Extracted biological identifiers do not establish independent patient origins.
- Potential biological dependencies between DNA sequences.
- Feature importance does not establish biological causation.

### 13. Ethical Considerations

The project uses publicly available datasets for educational and exploratory research purposes.

The implemented models are not intended for clinical diagnosis, treatment recommendations or medical decision-making.

### 14. Conclusion

The methodology integrates machine learning, explainable AI, high-dimensional gene expression analysis and biological sequence classification.

Particular attention is given to model interpretation, validation strategies and the limitations of biomedical data.

The project demonstrates the application of established computational techniques rather than proposing a novel machine learning algorithm.