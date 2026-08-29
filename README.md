# 🛡️ TruthLens AI — Fake News Detection System

<div align="center">

**AI-Powered Fake News Detection and Analysis**

An intelligent web application that analyzes news articles and predicts whether the content is **REAL or FAKE** using Natural Language Processing (NLP), Machine Learning, and AI-assisted analysis.

</div>

---

## 📌 Overview

**TruthLens AI** is a web-based Fake News Detection System designed to help users identify potentially misleading or false news content.

The user simply enters a **news headline and article content**, and the system analyzes the text and generates:

* Real/Fake prediction
* Confidence score
* Probability breakdown
* AI-generated analysis
* Important words or phrases influencing the prediction
* Detailed analysis report

The project combines **Machine Learning/NLP-based classification** with **Generative AI assistance** to provide a more understandable explanation of the prediction.

---

## 🎯 Problem Statement

The rapid growth of social media and online news platforms has made it easier for false and misleading information to spread.

Manually verifying every news article is:

* Time-consuming
* Difficult to scale
* Dependent on human fact-checking
* Challenging for large volumes of online content

Therefore, TruthLens AI aims to provide an automated system that can analyze news content and classify it as **Real or Fake**, while also providing an understandable explanation of the result.

---

## 💡 Proposed Solution

TruthLens AI uses a combination of:

**Natural Language Processing → Machine Learning → AI-Assisted Analysis**

The system processes the submitted news article, extracts meaningful textual features, performs classification, and generates a user-friendly analysis report.

### Basic Workflow

```text
User enters News
       ↓
Text Preprocessing
       ↓
NLP Feature Extraction
       ↓
Machine Learning Model
       ↓
Real / Fake Prediction
       ↓
Confidence Score
       ↓
AI-Assisted Explanation
       ↓
Analysis Report
```

---

# 🤖 AI Intervention

AI plays an important role in the application beyond simple classification.

### 1. NLP-Based Text Analysis

The system uses Natural Language Processing techniques to process the submitted article.

Typical processing includes:

* Text cleaning
* Lowercase conversion
* Tokenization
* Stop-word removal
* Stemming/Lemmatization
* TF-IDF feature extraction

---

### 2. Machine Learning Prediction

The processed text is converted into numerical features and provided to a trained classification model.

Possible models include:

* Logistic Regression
* Naive Bayes
* Support Vector Machine
* Random Forest

The selected model predicts whether the article is:

**REAL** or **FAKE**

---

### 3. Generative AI Assistance

Generative AI can be integrated into the application to provide a human-readable explanation of the prediction.

For example, instead of displaying only:

> **FAKE — 91% Confidence**

the system can provide:

> The article contains linguistic patterns and phrases that are commonly associated with previously identified misleading content.

The AI-generated explanation helps users understand the result rather than simply receiving a classification.

---

### 4. Google AI Studio / Gemini Integration

The application can use **Google AI Studio and the Gemini API** for AI-assisted analysis.

Google AI Studio can be used during development to:

* Prototype AI prompts
* Test Gemini responses
* Develop AI-assisted explanations
* Experiment with different prompts
* Integrate Gemini API functionality into the application

The Gemini API can be used to generate an additional natural-language explanation based on the classification result and article content.

> **Important:** Generative AI should be treated as an explanatory layer, not as the sole source of truth. The primary Real/Fake classification should come from the trained NLP/ML model.

---

# 🖥️ Application Features

## 1. Check News

The main page allows the user to enter:

* News headline
* Complete news article

The user then clicks:

**🔍 Analyze News**

The system processes the article and displays the prediction.

---

## 2. Prediction Result

The result section displays:

### Prediction

✅ **REAL NEWS**

or

❌ **FAKE NEWS**

### Confidence Score

Example:

**91.4%**

The application also displays:

* Fake probability
* Real probability
* Classification result

---

## 3. Analysis Report

The Analysis Report provides more detailed information.

It includes:

### Result Summary

* Prediction
* Confidence
* ML model used
* Analysis date

### AI Analysis

A simple explanation of why the article received the particular classification.

### Important Words

Displays important words or phrases that influenced the classification.

Example:

| Word/Phrase | Influence |
| ----------- | --------- |
| "shocking"  | High      |
| "miracle"   | High      |
| "breaking"  | Medium    |
| "confirmed" | Medium    |

### Probability Breakdown

```text
Fake Probability   ██████████████████░░  91.4%

Real Probability   ██░░░░░░░░░░░░░░░░░░   8.6%
```

---

# 🎨 User Interface

The application follows a **simple and minimal design philosophy**.

### Main Navigation

```text
🛡️ TruthLens AI

                    Check News    Analysis
```

Only two main sections are provided:

* **Check News**
* **Analysis**

No unnecessary dashboards, user management, admin panels, or complicated analytics are included.

---

# 🏗️ System Architecture

```text
                    ┌─────────────────┐
                    │      User       │
                    └────────┬────────┘
                             │
                             ▼
                    ┌─────────────────┐
                    │  React Frontend │
                    └────────┬────────┘
                             │
                             ▼
                    ┌─────────────────┐
                    │   Backend API   │
                    │ Flask / FastAPI │
                    └────────┬────────┘
                             │
                 ┌───────────┴───────────┐
                 ▼                       ▼
        ┌─────────────────┐     ┌─────────────────┐
        │ NLP/ML Pipeline │     │ Gemini / Gen AI │
        └────────┬────────┘     └────────┬────────┘
                 │                       │
                 ▼                       ▼
        ┌─────────────────┐     ┌─────────────────┐
        │ Real/Fake Result│     │ AI Explanation  │
        └────────┬────────┘     └────────┬────────┘
                 │                       │
                 └───────────┬───────────┘
                             ▼
                    ┌─────────────────┐
                    │ Analysis Report │
                    └─────────────────┘
```

---

# 🛠️ Technology Stack

### Frontend

* React
* Tailwind CSS
* JavaScript / TypeScript
* HTML5
* CSS3

### Backend

* Python
* Flask / FastAPI
* REST API

### Machine Learning

* Scikit-learn
* Pandas
* NumPy

### NLP

* NLTK
* TF-IDF Vectorization

### Generative AI

* Google AI Studio
* Gemini API

### Development

* Node.js
* npm
* Git
* GitHub
* VS Code

---

# 📂 Project Structure

```text
truthlens-ai/
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── Navbar
│   │   │   ├── NewsInput
│   │   │   ├── PredictionResult
│   │   │   ├── ConfidenceBar
│   │   │   └── AnalysisReport
│   │   │
│   │   ├── pages/
│   │   │   ├── CheckNews
│   │   │   └── Analysis
│   │   │
│   │   └── App
│   │
│   └── package.json
│
├── backend/
│   ├── app.py
│   ├── model/
│   │   ├── model.pkl
│   │   └── vectorizer.pkl
│   │
│   ├── preprocessing/
│   └── requirements.txt
│
├── dataset/
│   └── news_dataset.csv
│
├── .env.local
├── README.md
└── package.json
```

---

# 🚀 Getting Started

## Prerequisites

Make sure the following are installed:

* Node.js
* npm
* Python 3.x
* Git

---

## 1. Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd truthlens-ai
```

---

## 2. Install Frontend Dependencies

```bash
npm install
```

---

## 3. Configure Gemini API

Create a `.env.local` file in the project root:

```env
GEMINI_API_KEY=your_gemini_api_key
```

Obtain your API key through Google AI Studio.

**Never commit your API key to GitHub.**

Add the following to `.gitignore`:

```text
.env
.env.local
```

---

## 4. Run the Application

```bash
npm run dev
```

The application will start on the local development server.

---

# 🌐 Google AI Studio

The application can be developed and prototyped using **Google AI Studio**.

AI Studio provides an environment for experimenting with Gemini models and developing AI-powered functionality.

### AI Studio App

**TruthLens AI**

Google AI Studio project:

https://ai.studio/apps/279fa3b1-14f4-47ea-b1f2-28e1d896ad98

---

# 🔐 API Key Security

The Gemini API key must be stored securely using environment variables.

Example:

```env
GEMINI_API_KEY=your_api_key
```

Do not write the API key directly inside source code.

Do not upload `.env.local` to GitHub.

---

# 📊 Machine Learning Pipeline

The machine learning component follows these steps:

```text
Dataset
   ↓
Data Cleaning
   ↓
Text Preprocessing
   ↓
Train/Test Split
   ↓
TF-IDF Vectorization
   ↓
Model Training
   ↓
Model Evaluation
   ↓
Model Serialization
   ↓
Prediction API
```

---

# 📈 Model Evaluation

The trained model can be evaluated using:

* Accuracy
* Precision
* Recall
* F1 Score
* Confusion Matrix

Example:

```text
Accuracy  : 94%
Precision : 93%
Recall    : 95%
F1 Score  : 94%
```

> The values above are examples. The final README should be updated with the actual results obtained from your trained model.

---

# ⚠️ Important Disclaimer

TruthLens AI is an **AI-assisted classification system** and should not be considered a definitive fact-checking service.

A prediction of "Fake" does not automatically mean that an article is factually false, and a "Real" prediction does not guarantee that every statement in an article is true.

The system identifies patterns based on its training data and model behavior.

Users should verify important information using **reliable sources and professional fact-checking organizations**.

---

# 🔮 Future Enhancements

Possible future improvements include:

* URL-based news analysis
* Multilingual fake news detection
* Support for social media content
* Image and video misinformation detection
* Transformer-based NLP models
* BERT-based classification
* Improved explainable AI
* Real-time fact verification
* Browser extension
* News source credibility analysis

---

# 👩‍💻 Project Team

**Project:** TruthLens AI
**Domain:** Artificial Intelligence / Machine Learning / NLP
**Application Type:** Web Application
**Academic Area:** Computer Science and Engineering

---

# 📜 License

This project is developed for **educational and academic purposes**.

You may modify and extend the project according to your requirements.
