# Summer Internship – Intelligent Document Processing (IDP)

**Enrollment No:** 22AIML044  
**Name:** Liza H. Satasiya  
**Duration:** July – August 2025  
**Institution:** CSPIT, CHARUSAT – Department of AI & ML  
**Mentor:** Anuj Tailor  
**Guide:** Prof. Dheeraj Shringi  

---

## 📌 Project Overview

This internship focused on building an **Intelligent Document Processing (IDP)** system that automates the **classification and extraction** of structured information from diverse PDF documents.  

The project was divided into two modules:  

- **Drishti (दृष्टि)** → *Vision / Classification*: Automatically classifies documents into categories (bank statements, invoices, reports, etc.).  
- **Satya (सत्य)** → *Truth / Extraction*: Extracts and validates data from classified documents with high accuracy.  

---

## 🔑 Key Modules

### 1. Drishti – Document Classification
- Designed a pipeline to classify input documents based on layout & content.  
- Ensures correct routing of documents to specialized extraction logic.  

### 2. Satya – Document Extraction
- Implemented rule-based and coordinate-based extraction.  
- Tools & libraries used:  
  - **Python, Tabula, Pandas, Regex, Pydantic**  
- Annotated PDFs with bounding boxes for validation.  
- Produced structured outputs in **CSV** and **JSON (with coordinates)**.  

---

## 🧪 Testing & QA

- Automated test case generation using **PyCharm + Qodo**.  
- Focus areas: malformed PDFs, repeated fields, layout variations.  
- Achieved coverage:  
  - **Drishti** → ~61%  
  - **Satya** → ~15%  
- Enhanced reliability through regression tests.  

---

## 🔍 OCR Evaluation

Benchmarked three OCR tools for integration with Satya:  

| Tool        | Strengths                              | Limitations                        | Best Use Case                     |
|-------------|----------------------------------------|------------------------------------|-----------------------------------|
| **EasyOCR** | High accuracy, multi-language support  | Slower on large PDFs               | Multilingual / text-heavy docs    |
| **OCRmyPDF**| Fast, PDF-native, batch-friendly       | Limited layout adaptability        | Main pipeline OCR tool            |
| **Kraken**  | Trainable for complex fonts            | Slower, harder setup               | Specialized / historical docs     |

---

## 🚀 Deliverables

- Implementation of **Drishti** & **Satya** modules  
- Test suite with coverage reports  
- Batch OCR benchmarking scripts & CSV logs  
- Annotated PDFs for coordinate validation  
- Internship project report & presentation  

---

## 🎓 Skills Gained

- Intelligent Document Processing workflows  
- Python libraries: Tabula, Pandas, Regex, Pydantic  
- OCR benchmarking (EasyOCR, OCRmyPDF, Kraken)  
- Test automation & coverage analysis  
- Document workflow design & validation techniques  

---



