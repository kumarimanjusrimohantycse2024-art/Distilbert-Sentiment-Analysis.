# 🤖 Sentiment Stress-Test: DistilBERT vs. BERT

This repository contains a comparative analysis of **DistilBERT** (Student) and **BERT-Base** (Teacher) performance across complex linguistic structures.

## 📊 Overview
The objective is to verify if model distillation maintains "semantic nuance" in tricky scenarios like sarcasm and double negatives.

### Key Metrics Tracked:
- **Inference Latency:** Comparing the speed (ms) of a 6-layer vs. 12-layer architecture.
- **Robustness:** Testing model confidence across 10+ linguistic categories.

## 🧪 Categories Tested
- **Simple Polarity:** Baseline testing.
- **Sarcasm:** "Great job losing my order."
- **Double Negatives:** "I don't dislike this product."
- **Slang:** "This update is fire."

## 🛠️ Tech Stack
- **AI Framework:** Hugging Face Transformers
- **Models:** `distilbert-base-uncased` & `bert-base-uncased`
- **Visualization:** Seaborn, Matplotlib, Pandas
