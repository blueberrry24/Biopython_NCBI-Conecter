# Biopython_NCBI-Conecter

**📌 Project Overview**
----------------------------

This project is a beginner-friendly bioinformatics tool built using Python and Biopython that allows users to retrieve basic gene information from the NCBI database.

The program accepts either:

a gene name (e.g., BRCA1, TP53)

or an accession number (e.g., NM_007294)

Based on the input, it automatically selects the correct NCBI database and fetches:

Gene name

Gene description

Chromosome location

The retrieved information is displayed on the screen and also saved to a text file.

**🎯 Why this Project is Important**

Introduces real bioinformatics database access

Demonstrates how to use NCBI Entrez API

Teaches error handling and defensive programming

Builds a foundation for genomics, mutation analysis, and annotation pipelines

This project is ideal for students starting in bioinformatics.

**Technologies Used**

Python 3

Biopython

NCBI Entrez Programming Utilities

**📥 Installation**

Install Biopython before running the script:

pip install biopython

**▶️ How to Run**
Clone this repository or download the script

Open the file in Google Colab / Jupyter Notebook / Python IDE

Run the script

Enter:

a gene name (example: BRCA1)

or an accession number (example: NM_007294)

🧪 Example Input

BRCA1

📤 Example Output

Gene name detected → search Gene DB

Gene ID found: 672

Gene Name: BRCA1

Description: BRCA1 DNA repair associated

Chromosome: 17

Gene information saved to gene_info.txt

📁 Output File

The program creates a file named:

gene_info.txt

Sample file content:

Gene Name: BRCA1

Description: BRCA1 DNA repair associated

Chromosome: 17

🧠 How It Works (Simple Explanation)

Takes user input (gene name or accession number)

Detects the input type automatically

Searches the appropriate NCBI database

Fetches gene details using Gene ID

Displays and saves results

**🚀 Future Improvements**
-------------------------

Fetch protein information

Download FASTA sequences

Add mutation and SNP data

Support multiple genes

Build a web interface

**Author**
----------------------

Namrata Vishwakarma

B.Tech Bioengineering | VIT Bhopal

Beginner Bioinformatics Enthusiast
