<div align="center">

# 📄 PDF Merger

**A simple Python command-line tool for combining multiple PDF files into a single document.**

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PyPDF2](https://img.shields.io/badge/Library-PyPDF2-blue?style=for-the-badge)
![GitHub](https://img.shields.io/badge/Platform-Command%20Line-24292e?style=for-the-badge&logo=gnubash&logoColor=white)

[View Source Code](https://github.com/Sankethks27/PDF-Merger) · [Report an Issue](https://github.com/Sankethks27/PDF-Merger/issues)

</div>

---

## 📖 Overview

**PDF Merger** is a lightweight Python project that combines multiple PDF documents into one file using the `PyPDF2` library. Run the script from a terminal, specify how many files you want to merge, and enter their filenames in the order you want them to appear.

The merged document is written to **`merged-pdf.pdf`** in the current working directory.

## ✨ Features

- 📚 Merge multiple PDF files into a single PDF.
- 🔢 Choose the number of input documents at runtime.
- ⌨️ Enter filenames using an interactive command-line interface.
- 📑 Preserve the order in which the input PDFs are supplied.
- 💾 Save the output automatically as `merged-pdf.pdf`.
- 🪶 Simple implementation with a single Python dependency.

## 🛠️ Tech Stack

- **Language:** Python 3
- **Library:** [PyPDF2](https://pypi.org/project/PyPDF2/)
- **Interface:** Command line / terminal

## 📁 Project Structure

```text
PDF-Merger/
├── README.md
└── pdf_merger/
    ├── main.py          # Python script for merging PDFs
    ├── pdf1.pdf         # Example input PDF
    ├── pdf2.pdf         # Example input PDF
    ├── pdf3.pdf         # Example input PDF
    └── merged-pdf.pdf   # Example merged output
```

## 🚀 Getting Started

### Prerequisites

Make sure **Python 3** and **pip** are installed on your system.

### 1. Clone the repository

```bash
git clone https://github.com/Sankethks27/PDF-Merger.git
cd PDF-Merger
```

### 2. Install the dependency

```bash
python -m pip install PyPDF2
```

### 3. Run the script

```bash
cd pdf_merger
python main.py
```

> **Note:** On some systems, use `python3` instead of `python`.

## 💻 Usage

When the script starts, enter the number of PDFs to merge and provide their filenames one by one.

**Example terminal session:**

```text
How many pdfs do you want to merge?
3
Enter the name of pdf 1: pdf1.pdf
Enter the name of pdf 2: pdf2.pdf
Enter the name of pdf 3: pdf3.pdf
```

The script creates:

```text
merged-pdf.pdf
```

The input PDFs are appended in the same order in which they were entered.

**Important:** Run the script in the directory containing your input PDFs, or provide valid relative or absolute file paths. The output file is overwritten if a file named `merged-pdf.pdf` already exists in the working directory.

## ⚙️ How It Works

1. The program creates a `PdfWriter` instance.
2. It prompts the user for the number of PDF documents to merge.
3. It collects the filenames of the selected documents.
4. It appends each PDF to the writer in the entered order.
5. It writes the combined document to `merged-pdf.pdf` and closes the writer.

## 🔮 Possible Improvements

- Add a graphical interface for selecting files.
- Provide a custom output filename option.
- Add checks for missing or invalid PDF files.
- Support drag-and-drop file selection.
- Add automated tests and clearer error messages.

## 👨‍💻 Author

**Sanketh**

GitHub: [@Sankethks27](https://github.com/Sankethks27)

---

<div align="center">

**⭐ If you found this project useful, consider starring the repository!**

</div>

## 📧 **Contact**

**Sanketh Ks**  
- GitHub: [@Sankethks27](https://github.com/Sankethks27)
- LinkedIn: [Sanketh Ks](https://www.linkedin.com/in/sanketh-ks-181962273/)
- Email: sankethks27@gmail.com

---

⭐ **If you find this portfolio helpful or inspiring, please give it a star!** ⭐

---
