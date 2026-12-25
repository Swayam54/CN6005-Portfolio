# CN6005 Portfolio

This repository contains Python notebooks covering supervised learning, unsupervised learning, clustering, decision trees, and Naive Bayes techniques. The work is organised into lab exercises and lab sessions, with CSV datasets stored alongside the notebooks.

## Contents

### Lab Exercises

| Notebook | Topics covered |
| --- | --- |
| [`W3Exercise.ipynb`](Portfolio/Lab%20Exercise/W3Exercise.ipynb) | Titanic survival classification with K-nearest neighbours and logistic regression, including scaling and confusion-matrix comparisons |
| [`W4LabEx.ipynb`](Portfolio/Lab%20Exercise/W4LabEx.ipynb) | CIFAR-10 image classification with a convolutional neural network, pooling, batch normalisation, and Grad-CAM |
| [`W5LabExercise.ipynb`](Portfolio/Lab%20Exercise/W5LabExercise.ipynb) | Diabetes data clustering with K-means, TF-IDF representations, Sentence-BERT embeddings, PCA, and clustering metrics |

### Lab Work

| Notebook | Topics covered |
| --- | --- |
| [`W5Lab.ipynb`](Portfolio/Lab%20Work/W5Lab.ipynb) | Country-data K-means clustering, elbow visualisation, centroid analysis, cluster prediction, and silhouette scoring |
| [`W5Lab2.ipynb`](Portfolio/Lab%20Work/W5Lab2.ipynb) | AG News text clustering with Sentence-BERT embeddings, PCA, K-means, cluster-label comparisons, and cluster inspection |
| [`W7LabT.ipynb`](Portfolio/Lab%20Work/W7LabT.ipynb) | Decision-tree entropy and Gini calculations, pruning, cross-validation, grid search, and random forests |
| [`W8LabT.ipynb`](Portfolio/Lab%20Work/W8LabT.ipynb) | Categorical and text Naive Bayes, Laplace smoothing, bag-of-words and TF-IDF, movie review classification, and VADER sentiment comparison |

## Datasets

| File | Use |
| --- | --- |
| [`Country-data.csv`](Portfolio/datasets/Country-data.csv) | Country socioeconomic and health indicators for K-means clustering |
| [`agnewstest.csv`](Portfolio/datasets/agnewstest.csv) | AG News titles and descriptions with class labels for text clustering |
| [`diabetesN.csv`](Portfolio/datasets/diabetesN.csv) | Pima/diabetes data for classification and clustering exercises |
| [`titanic (1)(2).csv`](Portfolio/datasets/titanic%20%281%29%282%29.csv) | Titanic passenger records for survival classification |

## Running the Notebooks

The notebooks use common Python data science and machine learning libraries, including NumPy, pandas, Matplotlib, Seaborn, scikit-learn, TensorFlow/Keras, Yellowbrick, NLTK, and Sentence Transformers.

The notebooks can be opened with Jupyter locally or uploaded to Google Colab. Because some files use absolute Colab paths, update `/content/...` dataset paths to the location where each CSV is mounted before running those cells.
