# Problem Statement: PDF Merger

**Author:** Goutham

People often need to combine several PDF documents into one file. Merging them manually can take time, especially when there are many files or when their order matters.

Create a Python program that lets a user choose a folder containing PDF files, combines the selected files in filename order, and saves the result as a single PDF at a destination chosen by the user.

## Requirements

- Read PDF files from a user-specified source folder.
- Combine the PDFs in a predictable order.
- Let the user specify the output folder and output filename.
- Leave the original PDF files unchanged.
- Show a helpful message if the source folder does not exist or contains no PDF files.
- Report where the merged PDF was saved.

## Expected result

For example, if the source folder contains `Report1.pdf`, `Report2.pdf`, and `Report3.pdf`, the program should create one merged PDF containing those documents in that order.
