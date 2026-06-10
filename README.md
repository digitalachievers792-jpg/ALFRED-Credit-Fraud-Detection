# ALFRED-Credit-Fraud-Detection
 AI-powered credit card fraud detection system · React + FastAPI + RandomForest
<div align="center">

# 🏦 ALFRED
### AI-powered Credit Card Fraud Detection System

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white)

> Real-time fraud detection with 97%+ accuracy — built with Random Forest, dual FastAPI backends, and an AI chatbot assistant.

</div>

---

## 🚀 What is ALFRED?

**ALFRED** (Automated Layered Fraud Recognition & Early Detection) is a full-stack AI application that detects credit card fraud in real time. It combines a machine learning model with a conversational AI assistant to help banking professionals investigate suspicious transactions.

---

## ✨ Features

| Feature | Description |
|---|---|
| 🔍 Real-time Fraud Detection | Instant prediction on transaction data using Random Forest |
| 🤖 AI Chatbot | Ollama-powered chatbot for fraud investigation support |
| 📊 Interactive Dashboard | Visual analytics on transaction patterns |
| 🔐 Secure Login System | Authentication with session management |
| ⚡ Dual Backend Architecture | Separate FastAPI services for ML and chatbot |

---

## 🏗️ System Architecture

```
┌─────────────────────────────────────────┐
│           React Frontend (Vite)          │
│  Dashboard │ ChatBot │ Login │ Services  │
└──────────┬──────────────────┬────────────┘
           │                  │
    ┌──────▼──────┐    ┌──────▼──────┐
    │  FastAPI #1  │    │  FastAPI #2  │
    │  ML Service  │    │  AI Chatbot  │
    │  (Port 8000) │    │  (Port 8001) │
    └──────┬───────┘    └──────┬───────┘
           │                   │
    ┌──────▼───────┐    ┌──────▼───────┐
    │ RandomForest │    │    Ollama     │
    │   .joblib    │    │   LLM Model  │
    └──────────────┘    └──────────────┘
```

---

## 🛠️ Tech Stack

**Frontend**
- React 18 + Vite
- Custom CSS (no UI library)
- Axios for API calls

**Backend**
- FastAPI (Python)
- scikit-learn — RandomForestClassifier
- Ollama — local LLM for chatbot
- Joblib for model serialization

**ML Model**
- Algorithm: Random Forest
- Dataset: Credit Card Fraud dataset (284,807 transactions)
- Accuracy: 97%+
- Features: 28 PCA components + Amount + Time

---

## 📂 Project Structure

```
credit-fraud/
├── src/
│   ├── App.jsx
│   ├── Dashboard.jsx
│   ├── Logins.jsx
│   └── components/
│       ├── ChatBot.jsx
│       ├── NavBar.jsx
│       ├── Services.jsx
│       └── app.py          ← FastAPI ML backend
├── ChatBotOllama/
│   └── chatbot/
│       └── app.py          ← FastAPI Chatbot backend
├── checkFraud.py            ← Core fraud detection logic
├── RandomForestFraudModel.joblib
├── CreditFraud.csv
└── requirements.txt
```

---

## ⚙️ Setup & Run

### Prerequisites
- Python 3.10+
- Node.js 18+
- Ollama installed locally

### 1. Clone the repo
```bash
git clone https://github.com/digitalachievers792-jpg/ALFRED-Credit-Fraud-Detection.git
cd ALFRED-Credit-Fraud-Detection
```

### 2. Backend setup
```bash
pip install -r requirements.txt
python src/components/app.py        # ML backend on :8000
python ChatBotOllama/chatbot/app.py # Chatbot on :8001
```

### 3. Frontend setup
```bash
npm install
npm run dev
```

---

## 📧 Contact

[![Gmail](https://img.shields.io/badge/chr142365@gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:chr142365@gmail.com)
[![LinkedIn](https://img.shields.io/badge/Ch_Rehman-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ch-rehman-1244b83ba)

---

<div align="center">
<i>Built as a Final Year AI Lab Project @ SHCET Lahore</i>
</div>
