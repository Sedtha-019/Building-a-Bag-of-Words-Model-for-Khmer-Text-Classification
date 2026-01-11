# Building a Bag-of-Words Model for Khmer Text Classification

---

## Institute Information

**INSTITUTE OF TECHNOLOGY OF CAMBODIA**  
**DEPARTMENT OF APPLIED MATHEMATICS AND STATISTICS**

### Project Report  
**Title:** Building a Bag-of-Words Model for Khmer Text Classification  
**Major:** Data Science  
**Subject:** Information Retrieval & Web Analytics  
**Lecturer:** Khean Vesal  

### Students
- MAK NIMOL (e20210207)  
- MAO SEDTHA (e20211621)  
- PHALLYMAKARA (e20211154)  
- PHAO CHANTHIN (e20210227)  
- PHON SREYLEAP (e20211037)  

---

## Project Description

This project focuses on traditional **feature engineering techniques** for Khmer text classification. The study emphasizes Bag-of-Words (BoW), TF-IDF, sparsity analysis, and dimensionality reduction, rather than deep learning approaches.

The goal is to analyze how classical information retrieval methods perform on Khmer-language data and to discuss challenges specific to Khmer NLP.

---

## Dataset

- Source: CADT-IDRI Khmer News Dataset
- Classes:
  - Politics
  - Economics
  - Entertainment
  - Life
  - Sport
  - Technology

---

## Preprocessing

- Unicode normalization (NFC)
- Removal of non-Khmer characters
- Khmer stop-word removal (1000 stop words)
- Word-level tokenization
- Train / Validation / Test split with class balancing

---

## Feature Engineering

- Bag-of-Words (BoW)
  - Shape: (4668, 21689)
- TF-IDF (word-level)
  - Shape: (4668, 6916)
- Sparsity analysis (~99%)
- Dimensionality reduction using Truncated SVD

---
© Institute of Technology of Cambodia

