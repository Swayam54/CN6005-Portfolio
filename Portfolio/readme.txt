# CN6005 Artificial Intelligence — Group Coursework & Portfolio

**Lab Group:** Gr18 | **Coursework Group:** GR04  
**Group Leader:** Swayam Prakash Rai (`u2864452`)  
**Members:** Saurav Acharya (`u2873861`), Anish Thapa Magar (`u2865312`), Kushal Poudel (`u2867886`), Trilochan Pandey (`u2871873`)[cite: 21, 22]

---

## Overview

This repository/submission bundle contains the **CN6005 Artificial Intelligence** coursework deliverables across three applied tasks—supervised image classification, unsupervised text mining and clustering, and a Retrieval-Augmented Generation (RAG) student support AI agent—alongside solo lab/portfolio evidence.

### Key Results Summary

* **Task 1 — Image Classification (Multi-class Weather Dataset, $N = 1,125$):** CNN reached **95.86%** test accuracy (Macro AUC **0.9919**, **111,172** parameters) vs. ANN **81.66%** (Macro AUC **0.9505**, **25,334,148** parameters).
* **Task 2 — Text Mining & Clustering (BBC News Archive, $N = 2,127$ deduplicated):** Sentence-BERT (`all-MiniLM-L6-v2`) + K-Means achieved **95.91%** purity, **0.1251** Cosine Silhouette, and **0.9045** ARI vs. TF-IDF + K-Means (**90.31%** purity, **0.0343** Silhouette, **0.7776** ARI).
* **Task 3 — RAG AI Agent (University Student Support):** 12-entry JSON policy knowledge base (`student_support_kb.json`), Sentence-BERT retrieval with a **0.32** similarity threshold gate, and local `Qwen/Qwen2.5-1.5B-Instruct` (or optional Gemini API) generation; 100% retrieval accuracy across 5 test scenarios and safe out-of-scope fallback in **0.02s**.

---

## Repository & Submission Structure

```text
Gr18_GR04_SwayamPrakashRai.zip
├── Report_CGr04_MN_SwayamRai_2864452.pdf
└── SourceCode/
    ├── Task1_ImageClassification.ipynb
    ├── Task2_TextMining.ipynb
    ├── Task3_AIAgent.ipynb
    ├── datasets/
    │   ├── links.txt
    │   └── student_support_kb.json
    ├── screenshots/
    │   ├── Task1/
    │   ├── Task2/
    │   └── Task3/
    ├── requirements.txt
    └── README.txt
