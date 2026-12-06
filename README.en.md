# Equity Premium Prediction: Replicating Goyal, Welch & Zafirov (2024) and Extending It Through 2025

[한국어](README.md) | **English**

> Goyal, A., Welch, I., & Zafirov, A. (2024). A Comprehensive 2022 Look at the Empirical Performance of Equity Premium Prediction. *Review of Financial Studies*, 37(11), 3490–3557.

Final project (team project) for FIT 5020-01 Financial Data Analysis · Department of FinTech, Sungkyunkwan University · Fall 2026

The notebook, report and slides are written in Korean.

## Overview

- **Replication (1926–2021):** For all 46 predictors, we recompute the paper's Tables 2–7, Appendix Table A.1 and Figures 1–33 with the same data and methods, and compare them with the published numbers.
- **Extension (1926–2025):** We apply the same methods to data through December 2025 to check whether the paper's conclusions still hold.
- **Methods:** In-sample (IS) regressions use Newey–West (1 lag) t-statistics. Out-of-sample (OOS) performance is measured by the OOS R² with the Campbell–Thompson restriction (OOSCT R²). Significance follows the bootstrap in Internet Appendix IA.III (10,000 draws).

## Main results

- Of the 56 rows in Table 3, 53 IS R² values and 51 OOSCT R² values match the paper within ±0.02 percentage points. All 53 OOS start dates match the appendix.
- Table 5, Table 6 and Appendix Table A.1 are also largely replicated. Some specifications in Tables 2 and 4 still differ numerically. Table 7 and Figure 33 are reported only as exploratory analysis, because the paper does not specify how the forecasts are combined.
- Extending the sample to 2025 leaves the paper's main conclusion intact: most predictors fail to beat the historical mean out of sample. In 2022–2025 alone, after the paper's sample ends, predictors that were significant in the paper, such as tby (−2.11%), lty (−1.03%) and shtint (−3.04%), did worse than the historical mean.

See the [report](report/GWZ2024_재현보고서.pdf) and [slides](report/GWZ2024_재현과_2025_확장_발표.pdf) for details.

## Repository layout

```
.
├── code/
│   └── GWZ2024_replication.ipynb   # Full replication and extension (Colab/Jupyter)
├── data/                           # Input data (all publicly available)
│   ├── Data2025.xlsx               # Authors' data: returns, risk-free rate, 17 classic predictors
│   ├── gwz_data_csv.zip            # Real-time (vintage) data for the 29 new predictors, as of 2021
│   ├── gwz_data_csv_2025.zip       # The same predictors, as of 2025
│   └── INDPRO.csv, DGORDER.csv, AMDMVS.csv   # FRED macro series (to rebuild ogap and ndrbl)
├── results/
│   └── GWZ2024_재현결과.xlsx        # Result tables produced by the notebook (19 sheets)
└── report/
    ├── GWZ2024_재현보고서.pdf            # Report (24 pages)
    └── GWZ2024_재현과_2025_확장_발표.pdf   # Slides (9 pages)
```

The authors' data in `data/` come from the GWZ (2024) section of [Amit Goyal's website](https://sites.google.com/view/agoyal145/); the macro series come from [FRED](https://fred.stlouisfed.org/).

## How to run

### Google Colab (recommended)

1. Open `code/GWZ2024_replication.ipynb` in Colab.
2. In the file-upload cell, upload all six files in `data/`.
3. Run the cells from top to bottom. The result workbook (`GWZ2024_재현결과.xlsx`) and figures are saved to the working folder.

### Local Jupyter

```bash
pip install -r requirements.txt
jupyter notebook code/GWZ2024_replication.ipynb
```

The notebook finds the repository's `data/` folder, uses it as the working folder, and saves its outputs there.

### CRSP data (optional)

Section 1 connects to WRDS, downloads CRSP S&P 500 and value-weighted index returns, and checks them against the returns in the authors' file. CRSP data are licensed, so they are not included in this repository. Without a WRDS account, the notebook automatically uses the returns in the authors' file (`ret`) as the dependent variable; in that case, the 22 rows of Table 2 that need the CRSP value-weighted market return are not computed.

- The 10,000 bootstrap draws make a full run slow. For a quick check, set `N_BOOT` in Section 0-2 to 1,000.

## Notebook structure

| Section | Contents |
|---|---|
| 0–6 | Setup, CRSP download, data loading, dependent variable (log equity premium), real-time predictors, analysis functions |
| 7–8 | Table 3: replication (1926–2021) and extension (1926–2025) |
| 9 | Figures 1–32 |
| 10–11 | Table 4 (market timing), Table 5 (certainty equivalent) |
| 12 | Table 7 and Figure 33: combination forecasts (exploratory) |
| 13–15 | Table 2, Appendix Table A.1, Table 6 |
| 16–17 | Saving results and summary |

## Team

양예란 (Yeran Yang) · 이아름 (Areum Lee) · 조천룡 (Tianlong Zhao) — Department of FinTech, Sungkyunkwan University
