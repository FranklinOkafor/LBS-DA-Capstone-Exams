# Pipeline Wall-Thickness & Corrosion Risk in an Offshore Asset

**EMBA-31 Data Analytics 1 — Capstone Case Study 1 (Exploratory & Inferential Analytics)**
**Lagos Business School · April 2026**

Author: Franklin Okafor — Principal Corrosion and Inspection Engineer

## Live document

The full analysis is published on RPubs:
**<https://rpubs.com/MisterF/1432747>**

## What's in this repository

| File | Description |
|------|-------------|
| `capstone.qmd` | The Quarto source file. Includes the YAML header, all R code chunks, prose, hypothesis tests, regression, and operational priority list. |
| `SNEPCo-Cleaned-20260514.xlsx` | Cleaned and anonymised dataset (608 sensor readings, 21 analytical variables) used by the document. All Shell-specific identifiers have been replaced with generic codes — see the `cleanup_log` sheet for the full anonymisation decision record. |
| `README.md` | This file. |

## Reproducing the analysis

1. Clone or download this repository.
2. Open `capstone.qmd` in RStudio.
3. The first time you render, RStudio will prompt you to install the required R packages (tidyverse, readxl, janitor, broom, ggcorrplot, patchwork, skimr, FSA, rcompanion, ppcor, logistf, caret, pROC, car, effectsize, GGally).
4. Click **Render**. The document compiles top-to-bottom from the cleaned dataset to the operational priority list.

## Data anonymisation note

The raw extract that produced this dataset is proprietary corrosion-monitoring data and is **not** included in this repository. The version published here has been anonymised — pipe Plant codes, Thickness Measurement Location IDs, and Collection Point labels have all been replaced with generic identifiers. The `Plant Original`, `Collection Point Original`, and `TML Original` columns in the source file retained the original codes for traceability during the academic defence, but these columns are not used in any analysis.

## Submission

- RPubs live URL: <https://rpubs.com/MisterF/1432747>
- Submission date: May 2026
