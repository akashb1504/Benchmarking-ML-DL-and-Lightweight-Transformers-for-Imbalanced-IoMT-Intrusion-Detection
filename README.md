# Benchmarking ML, DL, and Lightweight Transformers for Imbalanced IoMT Intrusion Detection

## Overview

This repository presents a comparative evaluation of traditional machine learning, deep learning, and lightweight transformer-based models for intrusion detection in Internet of Medical Things (IoMT) environments under severe class imbalance.

The study focuses on the **performance–efficiency trade-off** and the ability of models to detect minority (benign) traffic.

---

## Dataset

Experiments are conducted using the CICIoMT2024 dataset:

https://cicresearch.ca/IOTDataset/CICIoMT2024/

The dataset contains multi-protocol IoMT network traffic with highly imbalanced class distribution (benign vs malicious).

---

## Data Preprocessing

The following preprocessing steps are applied:

* Missing values replaced with 0
* Duplicate records removed
* Binary classification:

  * Benign → 0
  * Malicious → 1

### Sampling Strategy

* **40% stratified sampling** applied to both training and test sets
* Class distribution preserved during sampling

### Class Imbalance Handling

* Random undersampling applied **only on training data**
* Ratio maintained: **Malicious : Benign = 8 : 1**
* Test set remains imbalanced to reflect real-world conditions

---

## Feature Representation

### ML / DL Models

* Raw numerical features (39 features)

### Transformer Models (ELECTRA, TinyBERT)

* Tabular data converted to text format:

```
feature1=value1 feature2=value2 ...
```

* Tokenized using HuggingFace tokenizers

---

## Models Evaluated

* Random Forest (RF)
* Convolutional Neural Network (CNN)
* ELECTRA-Small
* TinyBERT

---

## Evaluation Metrics

### Predictive Performance

* Accuracy
* Log Loss
* Precision, Recall, F1-score (class-wise)
* ROC-AUC
* PR-AUC

### Computational Performance (Edge Metrics)

* Training Time
* Inference Time
* Throughput (samples/sec)
* Latency (ms/sample)

---

## Key Results

### Random Forest

* High efficiency (low latency, high throughput)
* Severe bias toward malicious class (poor benign recall)

### CNN

* Slight improvement over RF
* Still limited minority class detection

### ELECTRA-Small

* Improved representation learning
* High computational cost with limited gain

### TinyBERT (Best Model)

* Highest accuracy (~0.97)
* Best benign detection:

  * Precision: 0.74
  * Recall: 0.24
  * F1-score: 0.36
* Strong ROC-AUC (~0.92) and PR-AUC (~0.996)
* Best trade-off between performance and efficiency among transformer models

---
## Conclusion

Traditional models (RF, CNN) are computationally efficient but fail to detect minority class instances. Transformer-based models improve detection performance, with TinyBERT providing the best balance between accuracy and efficiency. However, severe class imbalance remains a major challenge.

---

