# 🗳️ Secure Online Voting System for Institutional Elections
> **Using Data Science & Machine Learning** | B.Tech CSE | IILM University, Greater Noida

![Python](https://img.shields.io/badge/Python-3.10-blue?style=flat-square&logo=python)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-ML-orange?style=flat-square&logo=scikit-learn)
![Pandas](https://img.shields.io/badge/Pandas-Data-green?style=flat-square&logo=pandas)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?style=flat-square&logo=jupyter)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)

---

## 📌 About This Project

Online voting is becoming common in colleges and organizations — but most systems have **no intelligent fraud detection**. This project solves that by building a complete **ML-powered fraud detection layer** that monitors voting behaviour in real time and automatically flags suspicious activity.

> 🔍 **Suspicious patterns detected:** Multiple login attempts · Late-night voting · Unknown locations · Abnormal session durations

---

## 🎯 What I Built

| Component | Description |
|---|---|
| 🧹 **Data Pipeline** | End-to-end cleaning — missing values, duplicates, outliers, feature engineering |
| 📊 **EDA Dashboard** | 10+ charts revealing fraud patterns in voting behaviour |
| 🤖 **4 ML Models** | Logistic Regression, Decision Tree, Random Forest, SVM — trained & compared |
| 📈 **Evaluation** | Accuracy, Precision, Recall, F1, ROC-AUC, 5-Fold Cross Validation |
| 🌐 **Demo Website** | Working HTML/CSS/JS voting portal with live ML fraud detection |
| 📄 **Full Report** | 30-page project report with system architecture, flowcharts & results |

---

## 🤖 ML Model Results

| Model | Accuracy | F1-Score | ROC-AUC | Status |
|---|---|---|---|---|
| 🌲 **Random Forest** | **100%** | **100%** | **1.000** | ✅ Best Model |
| 🌿 Decision Tree | 100% | 100% | 1.000 | Standby |
| 📉 Logistic Regression | 99.0% | 97.8% | 0.993 | Standby |
| 🔴 SVM (RBF Kernel) | 97.0% | 93.3% | 0.995 | Standby |

> **Random Forest** chosen for deployment — most stable in 5-Fold CV (Mean F1: 0.981 ± 0.026)

---

## 📊 Key EDA Findings

```
🔴 Late night votes (11PM–5AM)  →  High suspicious rate
🔴 Login attempts ≥ 3           →  Strong fraud indicator (15.4% feature importance)  
🔴 Location mismatch             →  60% suspicious rate
🟡 Session < 10s or > 30min     →  Abnormal behaviour
🟢 Single attempt + daytime      →  Normal voter pattern
```

---

## 📁 Repository Structure

```
📦 Secure-Voting-System-DS-Project/
│
├── 📓 Data_Cleaning_EDA_Week7.ipynb          # Data cleaning + 10 EDA charts
├── 📓 Week8_ModelImplementation.ipynb        # 4 ML models + performance evaluation  
├── 📓 Week9_Results_Ethics_Bias.ipynb        # Results interpretation + ethics + bias
│
├── 📊 voting_records_raw.csv                 # Raw dataset — 509 records, 9 features
├── 📊 voting_records_cleaned.csv             # Cleaned dataset — 474 records, 12 features
│
├── 📄 Final_Project_Report.docx              # Complete 30-page project report
├── 📑 Week10_Final_Presentation.pptx         # Final presentation slides
├── 🌐 VoteSecure_IILM.html                   # Working demo website (open in browser!)
│
└── 📖 README.md
```

---

## 🚀 Quick Start

### Run in Google Colab (Zero Setup)
```
1. Click any .ipynb file above
2. Click "Open in Colab" button
3. Runtime → Run All
4. Done! All charts appear automatically ✅
```

### Run Locally
```bash
# Install dependencies
pip install pandas numpy matplotlib seaborn scikit-learn jupyter

# Run Week 7 — Data Cleaning & EDA
jupyter notebook Data_Cleaning_EDA_Week7.ipynb

# Run Week 8 — Model Implementation
jupyter notebook Week8_ModelImplementation.ipynb
```

### Demo Website
```
Just double-click VoteSecure_IILM.html — opens in any browser!

Login accounts:
  STU001 / pass123  →  Normal voter experience
  ADMIN  / admin123 →  Admin dashboard with ML metrics
  STU999 / hack123  →  Suspicious voter — gets flagged!
```

---

## 🛠️ Tech Stack

```python
# Data Processing
import pandas as pd        # Data manipulation
import numpy as np         # Numerical computing

# Visualization  
import matplotlib.pyplot as plt   # Charts & plots
import seaborn as sns             # Statistical visualization

# Machine Learning
from sklearn.ensemble import RandomForestClassifier
from sklearn.tree import DecisionTreeClassifier
from sklearn.linear_model import LogisticRegression
from sklearn.svm import SVC
from sklearn.metrics import accuracy_score, f1_score, roc_auc_score
from sklearn.model_selection import train_test_split, cross_val_score
```

---

## 📈 Feature Importance

```
session_duration_sec   ████████████████████████████████  51.8%  ← Most important
login_attempts         ████████                          15.4%
location_flag          ███████                           13.1%
votes_cast             ████                               7.7%
is_late_night          ███                                6.5%
login_hour             █                                  3.4%
others                 █                                  2.1%
```

---

## 🗂️ Project Timeline

```
Week 1–2  ✅  Project title, domain finalization, problem statement
Week 3–4  ✅  Dataset preparation, methodology, flowchart
Week 5    ✅  Mid-Term PPT presentation
Week 7    ✅  Data cleaning, preprocessing & EDA  (15 marks)
Week 8    ✅  Python coding, model implementation  (15 marks)
Week 9    ✅  Results interpretation, ethics, bias  (5 marks)
Week 10   ✅  Final report submission & viva         (5 marks)
```

---

## ⚖️ Ethics & Responsible AI

- 🔒 **Privacy** — Voter data encrypted and deleted post-election
- 👤 **Human oversight** — ML flags records only, human admin reviews before action
- ⚠️ **Bias acknowledged** — Class imbalance handled with `class_weight='balanced'`
- 🌙 **Time bias** — Late night workers may be unfairly flagged (documented limitation)
- 🤝 **Transparency** — All model decisions are explainable via feature importance

---

## 🔮 Future Improvements

- [ ] Build live Flask/Django web app for real-time monitoring
- [ ] Train on real institutional election data
- [ ] Apply SMOTE for better class imbalance handling
- [ ] Add biometric authentication (keystroke dynamics)
- [ ] Implement automatic periodic model retraining
- [ ] Expand to multi-institution deployment

---

## 📚 References

1. Breiman, L. (2001). *Random Forests.* Machine Learning, 45(1), 5–32
2. Pedregosa et al. (2011). *Scikit-learn: ML in Python.* JMLR, 12, 2825–2830
3. Kumar & Gupta (2022). *ML for Intelligent Institutional Systems.* Springer
4. Jain (2021). *Real-Time Activity Analysis using IoT.* IJCA, 183(15), 12–18

---

## 👨‍💻 About Me

**Abhishek Raj Bharti**  
B.Tech CSE — 1st Year  
IILM University, Greater Noida  

[![GitHub](https://img.shields.io/badge/GitHub-Follow-black?style=flat-square&logo=github)](https://github.com/YOUR-USERNAME)

---

<div align="center">

⭐ **If you found this project useful, please give it a star!** ⭐

*Made with ❤️ and lots of ☕ | IILM University 2025*

</div>
