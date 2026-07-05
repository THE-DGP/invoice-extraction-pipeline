# Automated Invoice Extraction Pipeline

An end-to-end intelligent document processing pipeline that extracts structured data from scanned receipts using a vision-language model — no manual data entry, no model training, no cloud infrastructure.

## What it does

Turns this (a scanned receipt image) into this (a clean database record) — automatically, with every extraction validated against business rules and benchmarked against human ground truth.

## Pipeline architecture

| Stage | What happens |
|---|---|
| Extract | Gemini 2.5 Flash reads the receipt image and returns 4 fields as JSON |
| Validate | Business rules check every record before it touches the database |
| Store | Clean records → `invoices_processed`, failures → `invoices_flagged` |
| Benchmark | Every field scored against SROIE human-verified ground truth |

## Results (SROIE benchmark, 10 receipts)

| Metric | Score |
|---|---|
| Clean pass rate | 100% |
| Company accuracy | 100% |
| Date accuracy | 100% |
| Total accuracy | 100% |
| Address accuracy | 100% |

## Setup

**1. Clone the repo**
```bash
git clone https://github.com/YOUR_USERNAME/invoice-extraction-pipeline.git
cd invoice-extraction-pipeline
```

**2. Install dependencies**
```bash
pip install -r requirements.txt
```

**3. Download the dataset**

Get the SROIE dataset from [Kaggle](https://www.kaggle.com/datasets/urbikn/sroie-datasetv2).
Place images in `data/images/` and annotations in `data/annotations/`.

**4. Add your API key**

Get a free Gemini API key from [Google AI Studio](https://aistudio.google.com/app/apikey).
Paste it into the `API_KEY` variable in Section 1 of the notebook.

**5. Run**

Open `invoice_pipeline_report.ipynb` in Jupyter and run top to bottom.
The single API-consuming cell is Section 7. Everything after it works off cached results.

## Tech stack

Python · Gemini 2.5 Flash API · SQLite · pandas · matplotlib

## Dataset

[SROIE — Scanned Receipts OCR and Information Extraction](https://www.kaggle.com/datasets/urbikn/sroie-datasetv2)