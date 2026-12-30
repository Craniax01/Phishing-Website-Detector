# Phishing Website Detection using Machine Learning

**Module:** CU6051NP Artificial Intelligence
**Student:** Milan Thapa
**College:** Informatics College Pokhara (London Metropolitan University)

---

## Introduction

Phishing is a cyber attack where criminals create fake websites that copy trusted brands such as banks or digital wallets (for example eSewa, Khalti or ConnectIPS in Nepal) to steal usernames, passwords and OTPs.

Most protection tools rely on **blacklists** of already-reported sites, so a brand-new phishing site can still reach users before it is listed.

This project proposes a **machine learning system** that looks at **30 characteristics of a website** (its URL, page content and domain information) and classifies it as:

- **Phishing** (`-1`)
- **Legitimate** (`1`)

---

## Dataset

| Property | Details |
|---|---|
| **Name** | Phishing Websites |
| **Source** | UCI Machine Learning Repository (University of California, Irvine) |
| **Link** | https://archive.ics.uci.edu/dataset/327/phishing+websites |
| **Creators** | Rami Mohammad and Lee McCluskey (University of Huddersfield) |
| **File** | `Training Dataset.arff` |
| **Records** | 11,055 websites |
| **Features** | 30 input features + 1 target column (`Result`) |
| **Feature values** | `-1` (phishing-like), `0` (suspicious), `1` (legitimate-like) |
| **Missing values** | None |
| **License** | CC BY 4.0 |

### Class distribution

| Class | Label | Count | Share |
|---|---|---|---|
| Legitimate | `1` | 6,157 | 55.7% |
| Phishing | `-1` | 4,898 | 44.3% |

### Feature groups

| Group | No. of features | Examples |
|---|---|---|
| Address bar based | 12 | IP address in URL, URL length, `@` symbol, `-` in domain, SSL state |
| Abnormal based | 6 | Request URL, URL of anchor, server form handler |
| HTML & JavaScript based | 5 | Redirects, on-mouseover, disabled right-click, pop-ups, iframes |
| Domain based | 7 | Domain age, DNS record, web traffic, PageRank, Google index |

A full description of every feature is in `Phishing Websites Features.docx` (included with the dataset download).

### How to load it

```python
pip install ucimlrepo
```

```python
from ucimlrepo import fetch_ucirepo

phishing = fetch_ucirepo(id=327)
X = phishing.data.features   # 30 features
y = phishing.data.targets    # Result column
```

---

## Algorithms

Five classification algorithms are compared on the same data:

| # | Algorithm | Type |
|---|---|---|
| 1 | Logistic Regression | Linear (baseline) |
| 2 | K-Nearest Neighbours (KNN) | Distance-based |
| 3 | Decision Tree | Single tree |
| 4 | Random Forest | Ensemble (bagging) |
| 5 | XGBoost | Ensemble (boosting) |

Models will be evaluated with a **confusion matrix**, **accuracy**, **precision**, **recall** and **F1-score**. Recall on the phishing class is the main focus, because missing a phishing site is the most dangerous error.

---

## Tools and Libraries

- Python 3, Jupyter Notebook (Anaconda)
- pandas, NumPy
- scikit-learn, XGBoost
- Matplotlib, Seaborn

---

## Project Status

- [x] **Coursework 1** – Research report and proposed solution (pseudocode and flowcharts)
- [ ] **Coursework 2** – Working prototype and model comparison

---

## Dataset Citation

Mohammad, R. and McCluskey, L. (2012) *Phishing Websites* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C51W2X
