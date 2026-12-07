Gene Splicing Boundaries Classification
A notebook-based machine-learning study of DNA sequence classification for identifying splice-junction categories.

Project overview
This notebook explores the classification of DNA sequences into three splice-junction categories:
- EI — exon-to-intron (donor) boundary
- IE — intron-to-exon (acceptor) boundary
- N — non-splice sequence
The notebook uses nucleotide-derived features and stop-codon-related features, then compares several supervised classification methods and a small number of unsupervised/outlier-detection experiments.
Dataset
The notebook describes a dataset of 3,190 DNA sequence records, each containing 60 nucleotides. The class counts recorded in the notebook are:
Class	Description	Records
EI	Exon–intron boundary	767
IE	Intron–exon boundary	768
N	Non-splice sequence	1,655
Total		3,190


The dataset is the UCI Machine Learning Repository's Molecular Biology (Splice-junction Gene Sequences) dataset:
- Dataset page: https://archive.ics.uci.edu/dataset/69/molecular+biology+splice+junction+gene+sequences
- DOI: https://doi.org/10.24432/C5M888
The notebook refers to the accompanying splice.data, splice.names, and splice.theory files. Download the dataset from UCI and configure the notebook's data-file path as required by your environment. The original notebook uses a Kaggle input path.
Notebook workflow
The existing notebook contains the following stages:
1. Data loading and exploration — loads the sequence records and examines the class distribution.
2. Nucleotide feature extraction — counts the nucleotide symbols A, T, G, C, D, N, R, and S in each sequence.
3. Stop-codon feature extraction — searches for the stop codons TAA, TAG, and TGA, using logic described in the notebook.
4. Preprocessing — encodes the target classes, one-hot encodes the stop-codon feature, standardizes nucleotide-count features, and creates a 70/30 train-test split.
5. Model experiments — evaluates several supervised classifiers and includes K-Means and One-Class SVM experiments.
6. Evaluation and discussion — reports accuracy and/or other metrics, confusion matrices, and observations about class-wise performance.
Algorithms included
Supervised classification
- K-Nearest Neighbors (KNN)
- Linear Discriminant Analysis (LDA)
- Logistic Regression
- Support Vector Classifier (linear kernel)
- Gaussian Naive Bayes
- Bernoulli Naive Bayes
- Extra Trees Classifier
Additional experiments
- K-Means clustering
- Principal Component Analysis (PCA) as part of the One-Class SVM experiment
- One-Class SVM
Recorded results
The following test accuracies are printed in the existing notebook:
Model	Recorded test accuracy
Support Vector Classifier (linear)	79.73%
Logistic Regression	79.62%
Bernoulli Naive Bayes	77.74%
K-Nearest Neighbors (3 neighbors)	77.64%
Linear Discriminant Analysis	76.28%
Gaussian Naive Bayes	73.35%


The Extra Trees experiment records a test error of approximately 18.70% (equivalent to approximately 81.30% accuracy), although the notebook does not explicitly print that accuracy as a metric. These are the notebook's recorded outputs, not independently reproduced or validated results.
Important limitations
The notebook is shared in its existing form; its code and experiments have not been independently validated or modified for this repository.

In particular:
- The stop-codon feature extraction function uses the known sequence class (EI, IE, or N) while deriving the feature. Since this derived feature is subsequently used to predict that same class, it introduces target leakage and may inflate classification performance.
- Standardization is performed before the train-test split, allowing information from the test data to influence preprocessing.
- The K-Means test clustering is fitted separately on the test set rather than assigning test records using the training-fitted cluster model.
- The One-Class SVM experiment converts its inlier/outlier predictions into two labels, which does not directly represent the notebook's original three-class classification task.
- Some narrative comments in the notebook describe additional clustering methods that are not clearly implemented in the executed cells.
For these reasons, the reported metrics should be interpreted cautiously and should not be treated as a leakage-free estimate of model generalization.
Tools and libraries
The notebook imports or uses:
- Python
- NumPy
- pandas
- Matplotlib
- Seaborn
- scikit-learn
The notebook metadata records Python 3.10.14. Exact package versions are not specified in the notebook.
Running the notebook
1. Download the dataset files from the UCI dataset page.
2. Open the .ipynb notebook in Jupyter Notebook, JupyterLab, or Kaggle.
3. Make the dataset files available and update the data path if your environment differs from the original Kaggle path.
4. Run the notebook cells in order.
Source and attribution
The notebook was originally accessed through Kaggle:

https://www.kaggle.com/code/pradeepgurav/gene-splicing-boundaries-classification

Original notebook author: pradeepgurav (as indicated by the Kaggle notebook URL).

This repository documentation describes the contents of that notebook. It does not claim authorship of the original notebook or its code. Retain appropriate attribution and check the original notebook's licence and reuse terms before redistributing its contents.
Dataset citation
Molecular Biology (Splice-junction Gene Sequences). (1991). UCI Machine Learning Repository. https://doi.org/10.24432/C5M888
