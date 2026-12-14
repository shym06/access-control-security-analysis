# access-control-security-analysis
 Access control security analysis
# Access Control Security Analysis

## What This Project Is

This project analyzes an **Access Control Dataset with Security Scores** to understand what security configurations drive a higher security score (4 vs 3) across cloud environments.

The dataset contains **300+ access control configurations** with **50+ security settings**, including:
- Authentication mechanisms (Password, MFA, SSO, Biometric)
- Authorization models (ABAC, RBAC, PBAC)
- Cloud providers (AWS, GCP, Azure, IBM Cloud)
- Encryption policies, logging, compliance, access levels, and more

We use **statistical analysis and machine learning (Random Forest)** to identify which settings are most strongly associated with a high security score.

---

## Key Findings

- **Cloud provider matters less than configuration discipline.** Average security scores are nearly identical across AWS, GCP, Azure, and IBM Cloud — what drives a score of 4 is the specific security controls enabled, not the provider chosen.

- **Five must-have controls drive high security scores.** Encryption Policies, Logging and Monitoring, Least Privilege Principle, Access Revocation, and Audit Trails are the top features influencing Security Score 4.

- **Low-privilege roles are the weakest link.** Guest and User role configurations score lower on average than Admin and SuperAdmin, meaning low-privilege access still needs strong controls and should not be overlooked.

---

## How to Run the Notebook

Click the badge below to open the analysis notebook directly in Google Colab:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/shym06/access-control-security-analysis/blob/main/analysis.ipynb)


### Manual Steps (if the badge does not work)

1. Open [Google Colab](https://colab.research.google.com/)
2. Click **File > Open notebook > GitHub**
3. Paste your repository URL
4. Select `analysis.ipynb`
5. Run the cells from top to bottom

When prompted, upload `access_control_dataset_with_security_score.csv` from your computer.

---

## Repository Contents

| File | Description |
|------|-------------|
| `analysis.ipynb` | Google Colab notebook with data cleaning, EDA, and machine learning analysis |
| `access_control_dataset_with_security_score.csv` | Raw dataset used for the analysis |
| `Presentation.pdf` | Non-technical PowerPoint presentation of findings |
| `README.md` | This file |

---

## Tools Used

- Python (pandas, numpy)
- Matplotlib & Seaborn (visualizations)
- Scikit-learn (Random Forest, cross-validation)
- Google Colab
