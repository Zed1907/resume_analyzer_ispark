# ⬡ Resume Analyzer (ML Engineer)

A lightweight, Flask-based web application that automatically evaluates PDF resumes against a Machine Learning Engineer Job Description. It utilizes `sentence-transformers` to calculate semantic similarity and performs a keyword-based skill gap analysis to rank candidates instantly.

**Note:** This project is specifically designed to run seamlessly in **Google Colab** rather than a local IDE like VS Code. It uses `pyngrok` to tunnel the local server out to the public web directly from your Colab notebook.

## 🚀 Features

- **Built for Colab:** No local environment setup required. Run everything in your browser.
- **Semantic Similarity:** Uses the `all-MiniLM-L6-v2` model from Hugging Face to compare resume text against a detailed ML Engineer JD.
- **Skill Gap Analysis:** Scans for missing domain-specific keywords across categories like Core ML, Deep Learning, GenAI/LLMs, MLOps, Cloud, Data Engineering, and Math.
- **Instant Ranking:** Automatically calculates scores, ranks candidates, and flags them as "Shortlisted" (Score ≥ 55%) or "Rejected".
- **Modern UI:** Built-in responsive HTML/CSS/JS frontend with smooth animations and progress bars.

## 🛠️ Technologies Used

- **Environment:** Google Colab
- **Backend:** Python, Flask
- **Machine Learning:** `sentence-transformers` (PyTorch)
- **PDF Processing:** `pdfplumber`
- **Data Handling:** `pandas`
- **Tunneling:** `pyngrok`

## 📦 Colab Setup & Installation

### 1. Prepare your Colab Notebook
Create a new notebook in [Google Colab](https://colab.research.google.com/) and paste the provided Python script into a single cell.

### 2. Get your ngrok Auth Token
Because Colab runs on Google's cloud servers, you need a way to access the web app running inside it. `ngrok` creates a secure tunnel for this.
1. Sign up or log in at [ngrok.com](https://ngrok.com/).
2. Go to the **Your Authtoken** section in the left-hand menu.
3. Copy your unique token.

### 3. Add the Token to the Code
Scroll to the very bottom of your Colab cell and locate this line:
```python
ngrok.set_auth_token("insert the ngrok token")
