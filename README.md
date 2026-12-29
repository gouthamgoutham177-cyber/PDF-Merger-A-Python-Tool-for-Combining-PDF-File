# PDF Merger

**Author:** Goutham

This project combines multiple PDF files from a folder into one PDF using Python and PyPDF2. The original PDF files are left unchanged.

## Requirements

- Python 3
- Jupyter support in VS Code or Jupyter Notebook
- PyPDF2

## Set up a virtual environment (Windows PowerShell)

Open PowerShell in the project folder and run:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install PyPDF2 ipykernel
```

If PowerShell blocks activation, you can install packages without activating the environment:

```powershell
.\.venv\Scripts\python.exe -m pip install PyPDF2 ipykernel
```

In VS Code, open `pdf_merge_python.ipynb`, click **Select Kernel**, and choose the Python interpreter inside this project's `.venv` folder. The virtual environment is optional; use the same Python environment for the notebook kernel and the packages you install.

If you are not using a virtual environment, install PyPDF2 from a notebook code cell:

```python
%pip install PyPDF2
```

## How to run

1. Open `pdf_merge_python.ipynb` in VS Code or Jupyter.
2. Select a Python kernel if prompted.
3. In the code cell, set `folder` to the directory containing the PDFs.
4. Set `output` to the desired output PDF path. The destination folder must already exist.
5. Run the code cell. The merged PDF will be saved to the path in `output`.

Example paths:

```python
folder = Path(r"C:\Users\ProjUser\OneDrive\Music\pdf")
output = folder / "Combined.pdf"
```

The program finds PDF files directly inside `folder`, sorts them by filename, and combines them in that order. It prints a message if no PDFs are found or when the merged file is saved.
