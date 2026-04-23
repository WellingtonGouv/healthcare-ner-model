# NER for Brazilian Psychiatric Records using BERTugues

This repository contains the official implementation of the Named Entity Recognition (NER) model described in the paper: **"Visualization of Unstructured Health Data Powered by Natural Language Processing"**.

The project focuses on extracting clinical entities from unstructured psychiatric notes in Portuguese, which serves as the foundation for an interactive temporal visualization tool (Gantt charts) to support clinical decision-making.

## 🚀 Overview

The core of this repository is a **BERTugues-based model** fine-tuned for the psychiatric domain. 
- **Language:** Portuguese (BR).
- **Architecture:** BERT (Bidirectional Encoder Representations from Transformers).
- **Domain:** Clinical Psychiatry.
- **Goal:** Identify 6 semantic categories including Diagnostics, Pharmaceuticals, Psychic Functions, and Symptoms.

## 📂 Repository Structure

- `ner-model.ipynb`: The main Jupyter Notebook containing the data preprocessing, training loop (5-fold cross-validation), and evaluation metrics.
- `README.md`: This file.

## 📊 Dataset

The model was trained and validated using the **PSYclinBR corpus**, a publicly available dataset for psychiatric NER in Portuguese provided by **Niero et al. (2023)**.

The **PSYclinBR corpus** is available at the link: [github.com/luizniero/PSYclinBr](https://github.com/luizniero/PSYclinBr)

## ⚙️ Requirements

To run the notebook, you will need Python 3.10+ and the following libraries:

```text
torch
transformers
pandas
numpy
scikit-learn
seqeval
```

You can install them using:
`pip install -r requirements.txt`

## 🧪 Results

The fine-tuned **BERTugues** model achieved the following performance after 5-fold cross-validation:

| Metric | Value |
| :--- | :--- |
| **Precision** | 0.80 |
| **Recall** | 0.84 |
| **F1-Score** | 0.82 |

---