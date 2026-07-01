<div align="center">

# 🧠 NeuroOmics

### A Distributed Multimodal Machine Learning Pipeline for Depression Risk Stratification using PySpark

<p>

<img src="https://readme-typing-svg.demolab.com?font=Poppins&weight=700&size=26&pause=1000&color=6C63FF&center=true&vCenter=true&width=900&lines=Distributed+Machine+Learning;Multimodal+Depression+Prediction;Apache+Spark+%7C+PySpark+%7C+Bioinformatics;Explainable+AI+for+Precision+Medicine"/>

</p>

<p>

<img src="https://img.shields.io/badge/Python-3.11-blue?style=for-the-badge&logo=python"/>
<img src="https://img.shields.io/badge/PySpark-4.0-orange?style=for-the-badge&logo=apachespark"/>
<img src="https://img.shields.io/badge/Apache%20Spark-Distributed-red?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Machine-Learning-success?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Bioinformatics-green?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Explainable-AI-purple?style=for-the-badge"/>

</p>

</div>

---

# 📖 Overview

NeuroOmics is a **distributed multimodal machine learning framework** developed for **depression risk stratification** using heterogeneous biological data.

Unlike traditional depression prediction systems that rely on a single data source, NeuroOmics integrates:

- 🧬 RNA-Seq Transcriptomics
- 🩸 Blood Biomarkers
- 🧠 EEG Neurophysiology

into a unified **Late Fusion Architecture** built entirely using **Apache Spark (PySpark MLlib)**.

The pipeline is designed to scale from local execution to large distributed Spark clusters without requiring code modifications.

---

# ✨ Features

- 🧬 RNA-Seq based depression prediction
- 🩸 Blood biomarker classification
- 🧠 EEG-based depression detection
- ⚡ Distributed Machine Learning with Apache Spark
- 📊 Weighted Late Fusion
- 🔬 Patient subtype discovery using K-Means
- 💊 Personalized therapy recommendation using ALS
- 🔍 SHAP Explainability
- 📈 Population-scale depression risk stratification

---

# 🏗 Pipeline

```text
               RNA-Seq
                  │
                  ▼
         Random Forest Model
                  │

Blood Biomarkers ─────────► Gradient Boosted Trees
                  │
                  ▼

             EEG Features
                  │
                  ▼
        Logistic Regression
                  │
                  ▼
         Weighted Late Fusion
                  │
                  ▼
      Depression Risk Score
                  │
     ┌────────────┴─────────────┐
     ▼                          ▼
Patient Subtypes      Therapy Recommendation
     │                          │
     └────────────┬─────────────┘
                  ▼
          SHAP Explainability
```

---

# 📊 Datasets

| Dataset | Samples | Features |
|----------|---------|----------|
| RNA-Seq (GSE98793 + GSE76826) | 224 | 18,059 genes |
| NHANES Blood Biomarkers | 9,440 | 29 biomarkers |
| MODMA EEG | 53 | 643 EEG features |

### Overall Statistics

| Metric | Value |
|---------|------:|
| Patients Processed | **9,717** |
| Gene Features | **18,059** |
| Blood Biomarkers | **29** |
| EEG Features | **643** |
| Therapy Options | **20** |

---

# 🤖 Machine Learning Models

| Module | Algorithm |
|---------|-----------|
| RNA-Seq | Random Forest |
| Blood Biomarkers | Gradient Boosted Trees |
| EEG | Logistic Regression |
| Clustering | K-Means |
| Recommendation | Alternating Least Squares (ALS) |
| Explainability | SHAP |

---

# 📈 Results

| Task | Performance |
|------|-------------|
| RNA-Seq Classification | **AUC = 0.75** |
| Blood Biomarker Classification | **AUC = 0.65** |
| EEG Classification* | **AUC = 0.99** |
| Therapy Recommendation | **RMSE = 1.07** |
| Therapy Recommendations | **2,995 Patients** |
| Patients Stratified | **9,717** |

> **Note:** EEG results are presented as a proof-of-concept because of the limited dataset size.

---

# 🧬 Biological Insights

The distributed clustering module identified **two biologically distinct depression subtypes**.

## Neuroinflammatory Subtype

- Elevated CRP
- Elevated White Blood Cell Count
- Higher Depression Risk

## Metabolic Dysregulation Subtype

- Elevated Triglycerides
- Elevated Creatine Kinase
- Distinct Metabolic Signature

---

# 🔍 Explainable AI

The SHAP analysis identified the three most influential biomarkers.

🥇 Creatine Kinase

🥈 C-Reactive Protein (CRP)

🥉 White Blood Cell Count

The framework generates:

- Global feature importance
- Patient-level explanations
- SHAP waterfall plots
- Feature dependence plots

---

# 🛠 Technology Stack

<p>

<img src="https://skillicons.dev/icons?i=python"/>

<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/pandas/pandas-original.svg" width="48"/>

<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/numpy/numpy-original.svg" width="48"/>

<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/jupyter/jupyter-original.svg" width="48"/>

<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/git/git-original.svg" width="48"/>

</p>

---

# 📂 Repository Structure

```text
NeuroOmics
│
├── data/
│
├── notebooks/
│
├── preprocessing/
│
├── models/
│
├── clustering/
│
├── fusion/
│
├── explainability/
│
├── recommendation/
│
├── results/
│
├── figures/
│
├── README.md
│
└── requirements.txt
```

---

# 🚀 Running the Project

```bash
git clone https://github.com/YOUR_GITHUB_USERNAME/YOUR_REPO_NAME.git

cd YOUR_REPO_NAME

pip install -r requirements.txt
```

Start Spark

```python
from pyspark.sql import SparkSession

spark = SparkSession.builder \
    .appName("NeuroOmics") \
    .getOrCreate()
```

Run the notebooks or pipeline modules.

---

# 📷 Visualizations

## Pipeline

```
assets/pipeline.png
```

---

## SHAP Summary Plot

```
assets/shap_summary.png
```

---

## SHAP Dependence Plot

```
assets/dependence_plot.png
```

---

# 📌 Future Work

- [ ] Single-cell RNA sequencing
- [ ] Multiomics Integration
- [ ] Cell-type Deconvolution
- [ ] Federated Learning
- [ ] Cloud Spark Deployment
- [ ] Longitudinal Depression Prediction
- [ ] Clinical Decision Support Integration

---

# 📚 Citation

```bibtex
@article{ruhama2026neuroomics,
  title={NeuroOmics: A Distributed Multimodal Machine Learning Pipeline for Depression Risk Stratification Using PySpark},
  author={Ruhama, Sadia},
  year={2026}
}
```

---

# 👩‍💻 Author

## Sadia Ruhama

**M.Sc. Student**

Department of Computer Science and Engineering

BRAC University

**Research Interests**

- Computational Biology
- Bioinformatics
- Machine Learning
- Explainable AI
- Multiomics Integration
- Precision Medicine

📧 **Email:** sadia.ruhama@g.bracu.ac.bd

---

<div align="center">

### ⭐ If you find this project useful, please consider giving it a Star!

</div>
