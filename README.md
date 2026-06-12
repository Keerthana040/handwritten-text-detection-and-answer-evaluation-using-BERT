# Handwritten Answer Evaluation using BERT  
### Proof-of-Concept | Mini Project (Sem 5)

A research prototype exploring automated evaluation of handwritten answer 
scripts using OCR and BERT-based semantic similarity scoring.

> 📦 This is the original notebook-based PoC. The production API version 
> is being built here → [handwriting-recognition-and-evaluation-using-BERT-prod](https://github.com/ks-suurya/handwriting-recognition-and-evaluation-using-BERT-prod.git)

---

## Problem Statement

Manual evaluation of handwritten answer scripts is time-consuming and 
subjective. This project explores whether OCR + NLP can automate the 
process — transcribing student handwriting and semantically comparing 
it to a model answer to generate an objective score.

## Pipeline
```
Handwritten Image → Preprocessing → OCR Transcription →
BERT Semantic Comparison → Similarity Score → Final Marks
```

## Key Components

- **CV Preprocessing** — image binarization, noise reduction, line 
  segmentation for cleaner OCR input
- **OCR Engine** — text extraction from handwritten answer images
- **BERT Semantic Scoring** — cosine similarity between student answer 
  and model answer embeddings to score beyond keyword matching
- **Automated Marking** — final score derived from similarity score × allocated marks

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Language | Python 3.9 |
| Deep Learning | PyTorch, Hugging Face Transformers |
| NLP Model | BERT (bert-base-uncased) |
| CV | OpenCV |
| Notebook | Jupyter |

## Results

| Metric | Value |
|--------|-------|
| OCR Accuracy | 99.94% |
| BERT Similarity Score (on test set) | 72% |
| Evaluation Agreement with Human Scorer | 70% |

*(Fill with your actual results from the project)*

## Setup & Run

```bash
# Create virtual environment
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Install dependencies
pip install torch transformers opencv-python jupyter

# Launch notebook
jupyter notebook
```

## Team

Built by [K S Suurya](https://github.com/ks-suurya) · Sem 5 Mini Project, 
BMS Institute of Technology and Management

---
> See the production API version of this project → 
> [handwriting-recognition-and-evaluation-using-BERT-prod](https://github.com/ks-suurya/handwriting-recognition-and-evaluation-using-BERT-prod.git)
