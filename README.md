# Clinical Trials Landscape

What diseases are being studied, by whom, and how that changed over 20 years of ClinicalTrials.gov.

**Status:** in progress · Level 1 · pandas and charts · Project 3 of 10 in my [data analysis portfolio](https://github.com/ElpidioG/DataAnalysis)

## Business questions

1. Which conditions have the most clinical trials?
2. How are trials split by phase, and how many reach Phase 3?
3. Who sponsors trials: industry, universities or government?
4. How did trial registrations change over time (for example during COVID-19)?

## Features

- [ ] Download a set of studies from ClinicalTrials.gov as CSV (for example, all interventional studies since 2005)
- [ ] Clean phase, status and date columns
- [ ] Top 20 conditions bar chart
- [ ] Trials by phase and by sponsor type
- [ ] Trials started per year, with 2020 highlighted
- [ ] Share of trials that were completed vs terminated or withdrawn
- [ ] Summary of findings

## Dataset

- **Name:** [ClinicalTrials.gov](https://clinicaltrials.gov/)
- **Source:** US National Library of Medicine
- **What's in it:** Registry of clinical studies worldwide, downloadable as CSV
- The raw data is not committed to this repo. See [`data/README.md`](data/README.md) for how to download it.

## Tech stack

- Python 3
- pandas
- matplotlib
- seaborn
- Jupyter

**Concepts:** Cleaning categorical data, `value_counts`, time trends, stacked bar charts

## Run locally

```bash
git clone https://github.com/ElpidioG/clinical-trials-landscape.git
cd clinical-trials-landscape
pip install -r requirements.txt
# download the dataset into data/ (see data/README.md)
jupyter notebook notebooks/analysis.ipynb
```

## Project structure

```
clinical-trials-landscape/
├── data/               # raw data (downloaded, not committed)
├── notebooks/
│   └── analysis.ipynb  # the full analysis, step by step
├── images/             # charts used in this README
├── requirements.txt
└── README.md
```

## Key findings

_To be written when the analysis is finished: the 3–5 most important insights, each with a chart._

## What I learned

_To be written when the project is finished._

## Author

**Elpidio Marquez** · [Portfolio](https://elpidiomarquez.com/) · [LinkedIn](https://www.linkedin.com/in/elpidio-guillermo-marquez-166bb3241/) · [GitHub](https://github.com/ElpidioG)
