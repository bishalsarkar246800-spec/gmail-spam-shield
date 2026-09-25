<div align="center">

# Smart Gmail Spam Cleaner

**Real-time Gmail spam & phishing classifier and interactive mailbox cleaning dashboard.**  
*Powered by Scikit-Learn (TF-IDF + Logistic Regression), SQLite3, Google OAuth 2.0 / IMAP, and Streamlit.*

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat&logo=python&logoColor=white)](https://www.python.org/)
[![Scikit-Learn](https://img.shields.io/badge/ML-Scikit--Learn-F7931E?style=flat&logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)
[![Streamlit](https://img.shields.io/badge/Dashboard-Streamlit-FF4B4B?style=flat&logo=streamlit&logoColor=white)](https://streamlit.io/)
[![SQLite](https://img.shields.io/badge/Database-SQLite3-003B57?style=flat&logo=sqlite&logoColor=white)](https://www.sqlite.org/)
[![Security](https://img.shields.io/badge/Security-OWASP%20Audited-10B981?style=flat)](SECURITY_AUDIT_REPORT.md)

</div>

---

## Overview & Key Features

**Smart Gmail Spam Cleaner** is an end-to-end Python machine learning application that connects to Gmail, scores incoming messages for spam/phishing probability in real time, persists deduplicated scan history in SQLite, and lets users inspect and move threats directly to Gmail Trash from a Neo-Brutalist Streamlit dashboard.

- **TF-IDF + Logistic Regression Pipeline (`train_model.py`):** Cleans and vectorizes labeled email text from `spam_dataset.csv`, evaluates precision/recall/F1 metrics, and serializes the trained pipeline via `joblib` (`spam_model.joblib`).
- **Real-Time Gmail Integration (`gmail_service.py`):** Supports Google OAuth 2.0 API and IMAP SSL inbox fetching, MIME text decoding, and one-click trashing of confirmed spam.
- **Persistent SQLite Scan History (`database.py`):** Primary-key upsert deduplication (`emails.db`) tracking scan timestamps, spam probabilities, and cleanup status.
- **Interactive Streamlit Dashboard (`app.py`):** Adjustable probability threshold, KPI summary cards, filterable tables (`table_helpers.py`), and OWASP Top 10 / XSS / IMAP injection hardening (documented in `SECURITY_AUDIT_REPORT.md`).

---

## Tech Stack & Architecture

| Layer | Technologies |
| :--- | :--- |
| **Machine Learning** | `scikit-learn` (`TfidfVectorizer` + `LogisticRegression`), `pandas`, `numpy`, `joblib` |
| **Frontend Dashboard** | `streamlit` (`.streamlit/config.toml`), custom HTML/CSS Neo-Brutalist styling |
| **Email Gateway** | `google-auth-oauthlib`, `google-api-python-client`, Python `imaplib` (SSL) |
| **Persistence** | Native Python `sqlite3` (`emails.db`) |

---

## Project Structure

```text
smart-gmail-spam-cleaner/
├── .streamlit/
│   └── config.toml                     # Streamlit theme & server configuration
├── app.py                              # Main Streamlit dashboard & classification UI
├── train_model.py                      # Preprocessing, TF-IDF + LR training & export
├── gmail_service.py                    # Gmail OAuth 2.0 / IMAP fetching & trash actions
├── database.py                         # SQLite3 schema, upserts & scan history
├── table_helpers.py                    # Dashboard table formatting helpers
├── spam_dataset.csv                    # Labeled Spam vs. Ham training dataset
├── requirements.txt                    # Python dependencies
├── run_app.command                     # Double-click macOS Streamlit launcher
├── SECURITY_AUDIT_REPORT.md            # OWASP Top 10 & SAST audit documentation
└── generate_full_report.py             # Automated academic/project report generator
```

---

## Getting Started / Local Setup

### Prerequisites
- **Python 3.10+**
- A Google Cloud OAuth 2.0 desktop `credentials.json` (or Gmail App Password for IMAP mode)

### Clone, Install & Train Model

```bash
git clone https://github.com/bishalsarkar246800-spec/smart-gmail-spam-cleaner.git
cd smart-gmail-spam-cleaner

python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# Train and export spam_model.joblib
python3 train_model.py
```

### Run the Dashboard

```bash
streamlit run app.py
# Or on macOS, double-click run_app.command
```

Open [http://localhost:8501](http://localhost:8501) in your browser.

---

## Author

**Bishal Sarkar**  
GitHub: [@bishalsarkar246800-spec](https://github.com/bishalsarkar246800-spec)
