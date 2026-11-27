# FASTA Analyzer

Upload a FASTA file and get a sortable report of every sequence in it.

**Status:** in progress · Level 2 · Libraries and web apps · Project 4 of my [bioinformatics portfolio](https://github.com/ElpidioG?tab=repositories)

**Live demo:** coming soon

## Features

- [ ] Parse multi-sequence FASTA files with `Bio.SeqIO`
- [ ] Table of ID, length, GC % and molecular weight
- [ ] Search and filter by ID or minimum length
- [ ] Download results as CSV
- [ ] Sample FASTA file to try it in one click

## Tech stack

- Python 3
- Streamlit
- Biopython
- pandas
- pytest

**Concepts:** Biopython, file uploads, pandas DataFrames, deployment

## Run locally

```bash
git clone https://github.com/ElpidioG/fasta-analyzer.git
cd fasta-analyzer
pip install -r requirements.txt
streamlit run app.py
```

Run the tests with `pytest`.

## Project structure

```
fasta-analyzer/
├── app.py              # Streamlit app
├── data/               # sample input files
├── tests/              # pytest tests
├── requirements.txt
└── README.md
```

## What I learned

_To be written when the project is finished._

## Author

**Elpidio Marquez** · [Portfolio](https://elpidiomarquez.com/) · [LinkedIn](https://www.linkedin.com/in/elpidio-guillermo-marquez-166bb3241/) · [GitHub](https://github.com/ElpidioG)
