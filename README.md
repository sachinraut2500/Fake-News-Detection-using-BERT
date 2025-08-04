# 📰 Fake News Detection with BERT

This project uses the power of BERT (Bidirectional Encoder Representations from Transformers) to classify news articles as **real** or **fake**.

## 📌 Key Features

- Uses `bert-base-uncased` pretrained model.
- Fine-tunes on your labeled fake news dataset.
- Handles both titles and full text.
- Outputs classification report (precision, recall, F1-score).

## 📂 Dataset Format

CSV file with columns:
- `title` (headline)
- `text` (full article text)
- `label` (0 for real, 1 for fake)

You can use datasets like:
- [Kaggle Fake News](https://www.kaggle.com/c/fake-news/data)
- [LIAR Dataset](https://www.cs.ucsb.edu/~william/software/liar_dataset.zip)

## ⚙️ How to Run

```bash
pip install transformers sklearn pandas tensorflow
python fake_news_detection_bert.py
