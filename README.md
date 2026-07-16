# 💰 AI Financial Advisor using RAG

An AI-powered Financial Advisor built using **Retrieval-Augmented Generation (RAG)** that provides intelligent financial guidance by answering user questions using trusted financial documents such as RBI reports, SEBI guidelines, NSE data, and uploaded finance PDFs.

---
image
## 🚀 Features

- 📄 Upload financial PDF documents
- 🤖 AI-powered financial question answering
- 📈 Investment guidance
- ⚠️ Risk analysis
- 📊 Financial explanations with data
- 🔍 Semantic document search using vector database
- 💾 Persistent vector database storage
- 🌐 API support for integration

---

## 🛠️ Tech Stack

- Python
- LangChain
- FAISS Vector Database
- Google Gemini API / OpenAI API
- Sentence Transformers
- PyPDF
- NumPy
- Pandas

---

## 📂 Project Structure

```
AI-Financial-Advisor/
│
├── create_vector_db.py      # Create vector database
├── ingest.py                # Load and process PDF files
├── rag.py                   # RAG pipeline
├── finance_api.py           # API implementation
├── risk_analysis.py         # Financial risk analysis
├── requirements.txt         # Required packages
├── vector_db.zip            # Saved vector database
└── README.md
```

---

## 📥 Installation

Clone the repository

```bash
git clone https://github.com/dishadas5159/AI-Financial-Advisor.git
```

Move into the project folder

```bash
cd AI-Financial-Advisor
```

Install dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Usage

### Step 1: Add Financial PDFs

Place your financial PDF documents inside the project folder.

Examples:

- RBI Reports
- SEBI Guidelines
- Mutual Fund Documents
- Financial Books
- Annual Reports

---

### Step 2: Create Vector Database

```bash
python create_vector_db.py
```

---

### Step 3: Ingest Documents

```bash
python ingest.py
```

---

### Step 4: Run the RAG System

```bash
python rag.py
```

Ask questions such as:

- Should I invest in Gold?
- Is SIP better than FD?
- What are SEBI investment guidelines?
- Explain inflation.
- Which investment has lower risk?

---

### Step 5: Run API

```bash
python finance_api.py
```

---

## 📊 Risk Analysis

The project can analyze:

- Investment Risk
- Market Trends
- Portfolio Suggestions
- Financial Safety
- Long-term Investment Planning

---

## 📚 Data Sources

- RBI Reports
- SEBI Guidelines
- NSE Data
- Financial Research Papers
- Uploaded PDF Documents

---

## 🎯 Future Improvements

- Streamlit Web Application
- Voice Assistant
- Real-time Stock Market Data
- Mutual Fund Recommendation
- Portfolio Optimization
- Interactive Charts
- Multi-language Support
- Personalized Financial Planning

---

## 📌 Requirements

- Python 3.12+
- Internet Connection
- API Key (Gemini/OpenAI)
- Financial PDF Documents

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a new branch
3. Commit your changes
4. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License.

---

## 👩‍💻 Author

**Nandini Barik**

AI & Data Analytics Enthusiast

GitHub: https://github.com/dishadas5159

---

⭐ If you found this project useful, please consider giving it a star!
