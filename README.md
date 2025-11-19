## Invoice Transformer (GitHub Version)

This repository contains a Python-based tool to convert invoices from external companies into another company’s standardized Excel format. It uses `ipywidgets` for interactive file uploads, `pdfplumber` for PDF text extraction, and `pandas` for structured data transformation. The project is designed to handle different invoice formats from multiple companies and cleanly transform them into a consistent, usable database. Focus on UI and `ipywidgets` is the reason why there is no .py file for now. The code will be updated and made separately to support .py format later. 

The GitHub version is functionally the same as the internal version, but uses anonymized data for confidentiality, including fake generated invoices.

---

## Output Demo

![Invoice Transformation Demonstration](Images/Demo.gif)

---

## Features

#### PDF Upload
- Upload invoices in PDF format interactively using `ipywidgets`, which allows to converts PDF content to a readable format using `BytesIO` and `pdfplumber`.

#### Company-Specific Text Filtering
- Automatically detects the source company from the invoice text using regex which then filters out irrelevant text, keeping only product tables for further processing.
- Handles multiple invoice versions per company.

#### Text Preprocessing
- Separates merged indexes and product names in extracted text.
- Removes overspilled product names into new lines for clean data.
- Converts uneven text into structured dataframes for further processing.

#### Product Matching
- Matches invoice products to your existing Excel database using regex.
- Handles complex scenarios: merged brackets, partial matches, and price rounding.
- Generates a list of matched and unmatched product names for review.
- Generates missing values as **"---"** to let the user know, which data is missing

#### Excel Output
- Creates a final Excel spreadsheet based on your database structure.
- Automatically formats rows, calculates totals, and converts totals to words.
- Supports custom invoice numbers and client selection via the interactive UI `ipywidgets`.

---

## Code Structure

1. **PDF Upload** – Uploads PDF files and stores them in a dictionary for later processing.  
2. **Text Filtering** – Detects company type and extracts only relevant invoice tables.  
3. **Text Cleaning** – Fixes merged indexes, removes overspill, and preprocesses text for dataframe conversion.  
4. **Dataframe Transformation** – Converts cleaned text into structured pandas dataframes.  
5. **Product Matching** – Matches invoice products against the company database.  
6. **Final Conversion** – Produces a final dataframe of converted invoice data.  
7. **Excel Export** – Generates a fully formatted Excel invoice spreadsheet.

---

## Planned Features and Improvements
- [ ] Add standalone `.py` application for non-Jupyter usage.  
- [ ] Modular `src/` package structure.  
- [ ] Unit tests for key functions.  
- [ ] GUI integration via `Streamlit` or `Flet`.  
- [ ] OCR support for scanned PDFs.  
- [ ] Improved regex matching and error handling for diverse invoice formats. Making the algorithm more robust.

---

## Installation

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/invoice-generator.git
cd invoice-generator
```

2. **Install dependencies**
```bash
pip install -r requirements.txt
