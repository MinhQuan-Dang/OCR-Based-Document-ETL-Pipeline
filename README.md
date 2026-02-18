# Automated OCR and Table Extraction ETL Pipeline

An end-to-end ETL pipeline that automatically extracts tables from PDF documents using layout object detection and converts approved table images into structured, responsive HTML using OCR (Google Gemini API).

This system is designed for high-volume document processing with human-in-the-loop quality control and full audit logging.

---

## 🚀 Overview

This project automates the extraction of tabular data from raw PDF documents through a multi-stage pipeline:

1. **Document Ingestion**
2. **Table Detection (Object Detection)**
3. **Table Image Cropping**
4. **Human Review (Table Validation)**
5. **OCR Processing (Gemini API)**
6. **Human Review (OCR Validation & Editing)**
7. **Structured HTML Output + Logging**

The pipeline is fully resumable and tracks all processing states via CSV logs.

---

## 🏗️ Architecture

The system follows a modular ETL design:

### 1️⃣ Extract – Table Detection
- Uses **DocLayout-YOLO (HuggingFace)** for document layout analysis.
- Detects bounding boxes classified as `table`.
- Crops detected regions into images.
- Saves extracted table images to:
dataset/table_ocr/image/local/<user_name>/


### 2️⃣ Transform – OCR Processing
- Approved table images are processed using the **Google Gemini API**.
- The model:
- Recognizes Vietnamese and structured text.
- Outputs a complete, responsive **HTML document**.
- Preserves table structure and formatting.
- HTML outputs are saved to:
dataset/table_ocr/text/local/<user_name>/


### 3️⃣ Load – Structured Output
- Final outputs are stored as structured HTML tables.
- Logs maintain processing status and traceability.

---

## 🔍 Human-in-the-Loop Quality Control

Two interactive review stages are implemented using `ipywidgets`:

### ✔ Table Extraction Review
- Review cropped table images.
- Accept / Decline incorrect detections.
- Prevents OCR waste and improves accuracy.

### ✔ OCR Review & Editing
- View rendered HTML alongside original image.
- Edit HTML manually if needed.
- Accept / Decline final OCR output.

This ensures high data quality and reliability.

---

## 📁 Project Structure
```
Automated OCR and Table Extraction ETL Pipeline/
│
├── code/
│ ├── table_extraction_pipeline.ipynb
│ ├── review_table_extract.ipynb
│ ├── table_ocr.ipynb
│ └── review_table_ocr.ipynb
│
├── dataset/
│ ├── raw_document/
│ └── table_ocr/
│
├── file_logs/
│ ├── raw_logs/
│ ├── table_logs/
│ └── ocr_logs/
│
├── doclayout_yolo/
```
---

## 📊 Logging & Tracking System

The pipeline maintains structured CSV logs:

- **Raw Log** → Tracks processed PDFs and detected table counts.
- **Table Log** → Tracks image review status and OCR processing state.
- **OCR Log** → Tracks final review and acceptance status.

This enables:
- Safe reprocessing
- Fault tolerance
- Batch scalability
- Audit trails

---

## 🛠️ Tech Stack

- Python
- Google Gemini API (OCR)
- DocLayout-YOLO (Layout Detection)
- OpenCV
- PyMuPDF
- Pillow
- Pandas
- NumPy
- ipywidgets

---

## 🎯 Key Features

- End-to-end automated ETL workflow
- Layout-aware table detection
- Structured HTML table generation
- Human-in-the-loop validation
- Fault-tolerant logging system
- Modular and scalable batch processing

---

## 💡 Use Case

Designed for:
- Government document digitization
- Legal/administrative records processing
- Large-scale PDF table extraction
- Semi-automated data digitization pipelines

---

## 📈 Future Improvements

- Replace notebook-based flow with a production API service
- Add database integration (PostgreSQL / MongoDB)
- Deploy as a web application
- Integrate queue-based parallel processing (Celery / RabbitMQ)