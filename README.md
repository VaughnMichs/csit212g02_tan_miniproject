# CSIT212 Mini Project — Generative AI Use, Study Behavior, and Exam Performance

**Course:** CSIT212 Quantitative Methods — Section **G02**
**Student:** TAN, VAUGHN MICHAEL L. — ID 23-0632-767 (workstation / random seed **767**)

A linear and multiple regression analysis of how students' generative-AI study habits and
confidence relate to their **midterm exam score**, using a personal random sample of **30**
students drawn from the 305-respondent survey `record_data.xlsx`.

## Research question

*Are students' generative-AI study habits and confidence levels linearly associated with their
midterm exam performance?*

- **Y:** `midterm`
- **X:** `ai_freq_n`, `ai_explain_n`, `ai_verify_n`, `try_first_n`, `confidence`, `prelim`
  (`grade` and `id` are never used as predictors)

## Files

| File | Description |
|---|---|
| `Tan_LinearRegression.ipynb` | The completed notebook (Parts A–H), executed top to bottom with all outputs and figures |
| `my_sample.csv` | My personal sample of 30 students (`random_state=767`) |
| `Tan_Dataset.csv` | Cleaned dataset with the encoded columns, `confidence` and the `ai_purpose` dummies |
| `record_data.xlsx` | Original dataset provided in the project ZIP (unchanged) |
| `dataset_README.txt` | Data dictionary supplied with the dataset |
| `requirements.txt` | Python packages needed to re-run the notebook |

## How to reproduce

```bash
pip install -r requirements.txt
jupyter notebook Tan_LinearRegression.ipynb   # Kernel -> Restart & Run All
```

The notebook regenerates `my_sample.csv` and `Tan_Dataset.csv` from `record_data.xlsx`, so a
full re-run gives exactly the same results (seed 767).

## Summary of findings

| Model | Predictors | R² | Adj. R² | RMSE | AIC |
|---|---|---:|---:|---:|---:|
| 1. AI-use frequency | 1 | 0.150 | — | 20.70 | — |
| 2. Prelim score | 1 | 0.454 | 0.435 | 16.58 | 257.63 |
| 3. AI behaviors | 4 | 0.365 | 0.263 | 17.89 | 268.20 |
| **4. Behaviors + confidence + prelim** | **5** | **0.816** | **0.778** | **9.62** | **232.97** |
| 5. Model 4 + ai_purpose dummies | 8 | 0.836 | 0.774 | 9.08 | 235.51 |

- Preferred model (Model 4): `midterm = -35.86 + 4.64·ai_freq_n + 11.93·ai_verify_n - 3.32·try_first_n - 0.27·confidence + 0.79·prelim`
- Significant at α = 0.05: **`prelim`** (p < 0.001) and **`ai_verify_n`** (p = 0.0001); `ai_freq_n`,
  `try_first_n` and `confidence` are not significant once the others are held constant.
- No multicollinearity (VIF 1.08–1.45); residuals pass Shapiro–Wilk (p = 0.813) and
  Breusch–Pagan (p = 0.808); Durbin–Watson = 1.743.
- 5-fold cross-validation: R² = 0.203 (SD 0.761), RMSE = 12.79 — much worse than the in-sample
  fit, so the model describes this sample but should not be used to predict individuals.
- Three influential points were flagged; removing them raised R² from 0.816 to 0.886 without
  changing any conclusion, so all 30 students were kept.
- Correlation is **not** causation: nothing here shows that using or verifying AI *causes* a
  higher or lower exam score.

## Note on the data

305 respondents, 19 columns, collected 6–18 November 2026. The sample of 30 is drawn **without
replacement** with `random_state = 767` (last three digits of the student ID); the seed makes the
sample — and therefore every statistic in the notebook — exactly reproducible.
