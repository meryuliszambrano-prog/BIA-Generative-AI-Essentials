# Assignment 13 – Generative AI Essentials

**Building and Training a Mini-GPT Text Generator with TensorFlow/Keras**

Student: Meryulis Zambrano | Diploma in Business Intelligence Analyst (BIA) – Willis College
Course: Introduction to AI – Lesson 13 (Generative AI Essentials)

---

## Project Description

This project builds a small **Generative Pre-trained Transformer (mini-GPT)** from scratch with TensorFlow/Keras, trains it on a public-domain book, and uses it in a simple **content creation application**.
The goal is to understand how GPT models work: tokenization, embeddings, masked self-attention, next-token probabilities and text generation.

## Dataset

| | |
|---|---|
| Source | Project Gutenberg, eBook #11 |
| Book | *Alice's Adventures in Wonderland*, by Lewis Carroll |
| License | Public domain |
| Size | about 150,000 characters after cleaning |

The notebook downloads the book automatically. The Gutenberg header and footer are removed, quotes and dashes are normalized, and the text is split 90% training / 10% validation.

## Methodology

1. **Dataset preparation:** download, cleaning and exploration (summary table and top-15 words chart)
2. **Tokenization:** character-level tokenizer (each unique character gets an ID); training windows of 100 characters where the target is the input shifted by one
3. **Model architecture (mini-GPT):**
   - token embedding + position embedding
   - 2 transformer blocks with **masked (causal) multi-head self-attention**, feed-forward layers, residual connections and layer normalization
   - dense output layer with one score per character
4. **Training:** Adam optimizer, sparse categorical cross-entropy loss, accuracy metric, EarlyStopping on validation loss, sample text printed during training
5. **Evaluation:** loss, accuracy and perplexity; training history chart
6. **Text generation:** next-character probability chart and comparison of temperatures (0.3, 0.8, 1.3)
7. **Application demo – Story Starter Generator:** creates several story openings from a character or theme, ends them at a complete sentence and shows them in a table

## Model Summary

| | Mini-GPT (this project) | GPT-2 small (reference) |
|---|---|---|
| Tokens | characters (~70) | sub-words (50,257) |
| Context window | 100 | 1,024 |
| Transformer blocks | 2 | 12 |
| Parameters | ~0.3 million | 124 million |

## Repository Contents

| File | Description |
|---|---|
| `Assignment_13_Generative_AI.ipynb` | Colab notebook with code, comments, charts and outputs |
| `Assignment_13_Report.pdf` | Report (3 pages) |
| `README.md` | Project description and setup instructions |

## Setup and How to Run

1. Open `Assignment_13_Generative_AI.ipynb` in **Google Colab**.
2. Select **Runtime → Change runtime type → T4 GPU** (recommended; it also runs on CPU, more slowly).
3. Select **Runtime → Run all**. The book is downloaded automatically from Project Gutenberg.
   - If the download fails, download `pg11.txt` from Project Gutenberg, upload it in the Colab **Files** panel and set `file_path = "pg11.txt"`.
4. Training stops automatically with EarlyStopping (maximum 30 epochs).
5. In section 7.1, type your own seed (for example, `The Cheshire Cat`) and press **Enter**.

**Requirements:** Python 3, TensorFlow 2.x / Keras 3, NumPy, pandas, Matplotlib (all pre-installed in Google Colab).

## Ethical Considerations

- Only public-domain text was used for training.
- Generated text can contain errors or invented content, so a person should review it before publishing.
- Content created with AI should be disclosed.

## Technologies

Python · Google Colab · TensorFlow · Keras · NumPy · pandas · Matplotlib · Git/GitHub

---

*AI tools (Claude) were used to support code development, code review, visualizations and report writing.*
