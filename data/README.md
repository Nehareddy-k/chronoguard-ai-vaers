# 📂 ChronoGuard AI — Dataset Guide

## Data Source
All data used in this project comes from the public **U.S. CDC / FDA Vaccine Adverse Event Reporting System (VAERS)** covering domestic reports from **2020 through 2026**:

- **Official Public Download:** [https://vaers.hhs.gov/data/datasets.html](https://vaers.hhs.gov/data/datasets.html)
- **Three linked CSV tables per year (joined on `VAERS_ID`):**
  1. `YYYYVAERSDATA.csv` — Patient age/sex, unstructured narrative (`SYMPTOM_TEXT`), medical history (`HISTORY`), dates (`VAX_DATE`, `ONSET_DATE`, `NUMDAYS`), and outcome checkboxes (`DIED`, `L_THREAT`, `HOSPITAL`, `DISABLE`, `ER_ED_VISIT`, `OFC_VISIT`)
  2. `YYYYVAERSVAX.csv` — Vaccine type, brand name (`VAX_NAME`), manufacturer, and dose series
  3. `YYYYVAERSSYMPTOMS.csv` — Standardized **MedDRA** (*Medical Dictionary for Regulatory Activities*) medical terms coded by VAERS staff

## Why Raw Data & Model Weights Are Excluded
- Raw yearly VAERS CSVs (`1,271,723` primary rows across 7 years) and trained model checkpoints (`400 MB+`) exceed GitHub's `100 MB` file limit and are excluded from version control.
- Download the official `2020–2026` yearly VAERS ZIPs from the link above and run **`01_data_prep.ipynb`** to reproduce the cleaned `1,144,442`-row dataset (`ORDER = 1` primary reports only, `<20`-char entries dropped, `208` cross-year duplicates removed, and `latin1` apostrophe glitches repaired) and strict temporal splits (`<= 2025` training/validation vs. locked `2026` evaluation).

> ⚠️ **VAERS Data Notice:** VAERS is a passive, voluntary early-warning reporting system without total vaccine dose denominators. Reports represent unverified signals and cannot be used alone to determine vaccine causality.
