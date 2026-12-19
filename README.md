# pdf-convert-ocr
Zenity-based Ubuntu utility for bidirectional PDF conversion and English/Malayalam OCR.
# pdf-convert-ocr

A lightweight, offline Zenity-based desktop utility for Ubuntu that handles bidirectional PDF conversion and searchable OCR with **English and Malayalam** support.

## Features
- **PDF to Office:** Convert PDFs into editable Word (`.docx`) and spreadsheet (Excel/Calc) files using `pdf2docx`, `pdfplumber`, `pandas`, and `openpyxl`.
- **Office & Images to PDF:** Convert Office documents and images directly into PDFs via LibreOffice and `img2pdf`.
- **Offline OCR (English & Malayalam):** Make scanned PDFs searchable and selectable using `ocrmypdf` and `tesseract-ocr`.
- **File Manager Integration:** Includes ready-to-use right-click scripts for **Nautilus** and **Nemo**, plus an applications menu launcher (and easy manual setup for Thunar custom actions).
- **100% Local Processing:** All conversions and OCR run offline on your machine; no files are uploaded anywhere.

## Download
Download the latest `.deb` package from the [Releases page](https://github.com/msn-eng/pdf-convert-ocr/releases/download/v1.2-1/pdf-convert-ocr_1.2-1_all.deb) (`pdf-convert-ocr_1.2-1_all.deb`).

## Installation
Open a terminal in your `Downloads` folder and install using `apt` so dependencies are resolved automatically:

```bash
cd ~/Downloads
sudo apt install ./pdf-convert-ocr_1.2-1_all.deb
