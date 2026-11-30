# South Florida Home Values

How home values in Miami, Fort Lauderdale and West Palm Beach changed over 25 years, compared with the US.

**Status:** in progress · Level 1 · pandas basics · Project 3 of 10 in my [data analysis portfolio](https://github.com/ElpidioG/DataAnalysis)

## Business questions

1. How have typical home values in South Florida changed since 2000?
2. How does South Florida compare with the US average?
3. Which ZIP codes grew the fastest in the last 5 years?
4. How big were the 2008 drop and the post-2020 jump?

## Features

- [ ] Download the Zillow Home Value Index (ZHVI) CSV by metro and by ZIP code
- [ ] Reshape the data from wide to long format with `melt`
- [ ] Filter to Miami-Fort Lauderdale-West Palm Beach and the US
- [ ] Line chart of home values over time with key events marked
- [ ] Year-over-year % change
- [ ] Top 10 fastest-growing ZIP codes in Miami-Dade and Broward
- [ ] Summary of findings

## Dataset

- **Name:** [Zillow Home Value Index (ZHVI)](https://www.zillow.com/research/data/)
- **Source:** Zillow Research
- **What's in it:** Monthly typical home values by metro, city and ZIP code
- The raw data is not committed to this repo. See [`data/README.md`](data/README.md) for how to download it.

## Tech stack

- Python 3
- pandas
- matplotlib
- Jupyter

**Concepts:** Wide vs long data (`melt`), time series, percent change, rolling averages

## Run locally

```bash
git clone https://github.com/ElpidioG/south-florida-home-values.git
cd south-florida-home-values
pip install -r requirements.txt
# download the dataset into data/ (see data/README.md)
jupyter notebook notebooks/analysis.ipynb
```

## Project structure

```
south-florida-home-values/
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
