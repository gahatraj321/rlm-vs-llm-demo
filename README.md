# RLM vs LLM Demo (Streamlit App)

## Overview

This project demonstrates the difference between:

* **Normal LLM** (single-pass prompting with limited context)
* **RLM-style pipeline** (retrieval + reasoning)

It helps visualize why retrieval improves performance on long documents.

---

##  Features

* Compare LLM vs RLM answers side-by-side
* Simulate long-context limitations
* Chunking and retrieval system
* Built-in demo dataset
* Works with or without OpenAI API

---

##  Installation

```bash
pip install -r requirements.txt
```

---

## ▶ Run the App

```bash
streamlit run app.py
```

---

## Optional API Setup

```bash
setx OPENAI_API_KEY "your_api_key"
```

If no API key is provided, the app uses a heuristic fallback.

---

## How It Works

* **Normal LLM:** Uses truncated context and answers directly
* **RLM Pipeline:** Splits text → retrieves top chunks → answers using relevant context

---

## Purpose

To demonstrate how **retrieval-based systems outperform standard LLMs** on long-context tasks.

---

##  Author

Sujan Gahatraj
