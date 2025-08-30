# Nigeria Life Expectancy & Under‑5 Mortality — EDA + Regression (World Bank)

This project explores trends in **life expectancy at birth** and **under‑5 mortality** for Nigeria using World Bank indicators. It includes data cleaning, reshaping, exploratory analysis with regression plots, and several linear regression models for prediction.

> **Notebook**: `Nigeria_life_mort.ipynb`  
> **Data Source**: World Bank (downloaded as `Data_Extract_From_Health_Nutrition_and_Population_Statistics.xlsx`, sheet **Data**).

---

## 🎯 Objectives
- Clean and reshape World Bank indicator data (wide → long), then rebuild a tidy, year‑indexed feature table.
- Visualize trends and simple regressions per indicator.
- Model **life expectancy at birth** (male/female) using:
  - **Year** (simple linear regression).
  - **Year + Physicians (per 1,000 people)** (multiple linear regression).
  - **Year + Current health expenditure per capita (current US$)** (multiple linear regression).
  - (Attempt) **Year + Under‑5 mortality** → outcome: life expectancy (failed model).

---

## 📦 Data & Features

From the notebook:
- Indicators include (not exhaustive):  
  - **Life expectancy at birth, female (years)**  
  - **Life expectancy at birth, male (years)**  
  - **Mortality rate, under‑5, female (per 1,000)**  
  - **Mortality rate, under‑5, male (per 1,000)**  
  - **Hospital beds (per 1,000 people)**  
  - **Physicians (per 1,000 people)**  
  - **Current health expenditure per capita (current US$)**
- Years are parsed from column labels like `YYYY [YRYYYY]` into an integer `Year` column.
- Rows with missing values are dropped where needed; 2024 column was removed before melting due to data availability.
- Final tidy table assembled as `merged_df` with **one row per Year** and each indicator as a separate column.

---

## 🧹 Data Preparation (Notebook Steps)

1. **Load Excel** (`sheet_name="Data"`).
2. **Drop NAs**, reset index.
3. Convert `YR` year columns to numeric and **drop** `2024 [YR2024]` (incomplete column).
4. **Melt** the dataset (wide → long) with `pd.melt`, then rebuild a tidy year‑wise table by merging each series into a single `merged_df` keyed on `Year`.
5. **EDA**
   - `seaborn` style set to `whitegrid`.
   - **Regression plots (lmplot)** for each indicator vs `Year`.
   - **Correlation matrix** heatmap of indicators.
   - **Percent change** (computed in‑notebook) for selected indicators between **1964** and **2023**:
     - **Life expectancy**: Female **+39.12%**, Male **+54.08%**  
     - **Under‑5 mortality**: Female **−68.44%**, Male **−67.45%**

> Note: train/test splits use `shuffle=False` to respect the time order.

---

## 📈 Modeling & Results

### 1) Simple Linear Regression (Feature: **Year**)

**Target: Life expectancy at birth (female)**  
- **MAE**: `0.2355`  
- **R²**: `0.9085`  
- **MSE**: `0.2668`  
- **Predictions**:  
  - 2024 → **54.56** years  
  - 2025 → **54.78** years  

**Target: Life expectancy at birth (male)**  
- **MAE**: `0.2521`  
- **R²**: `0.8964`  
- **RMSE**: `0.2963`  
- **Predictions**:  
  - 2024 → **54.43** years  
  - 2025 → **54.72** years  

---

### 2) Multiple Linear Regression (Features: **Year + Physicians per 1,000**)

**Target: Female life expectancy**  
- **MAE**: `0.3065`  
- **R²**: `0.7709`  
- **RMSE**: `0.3213`  

**Target: Male life expectancy**  
- **MAE**: `0.3257`  
- **R²**: `0.6477`  
- **RMSE**: `0.3733`  

---

### 3) Multiple Linear Regression (Features: **Year + Current health expenditure per capita**)  

**Target: Female life expectancy**  
- **MAE**: `0.4008`  
- **R²**: `0.3191`  
- **RMSE**: `0.4095`  

**Target: Male life expectancy**  
- **MAE**: `0.3257`  
- **R²**: `0.6477`  
- **RMSE**: `0.3733`  

> The **Year + Under‑5 mortality** model for life expectancy **failed** (in the notebook it returned **R² ≈ −0.305** and **RMSE ≈ 89.88**), indicating a misspecified relationship and/or severe scale/collinearity issues in that formulation.

---

## 🔎 Highlights & Interpretation

- **Strong linear trend with Year** explains life expectancy well (R² ~ 0.90), making simple linear models surprisingly effective for interpolation near the observed time range.
- Adding **Physicians per 1,000** improves interpretability but not performance vs. using Year alone; for males the fit is moderate (R² ~ 0.65), for females lower (R² ~ 0.77 vs. 0.91 with Year only).
- Adding **Current health expenditure per capita** in this setup underperforms for females (R² ~ 0.32), suggesting either data gaps, lag effects, non‑linearities, or collinearity with Year.
- The **mortality‑as‑feature** attempt shows that naively combining differently scaled time‑trending indicators can yield unstable models. Proper scaling, de‑trending, lags, or non‑linear models may be needed.

> **Caution:** Forecasts for **2024–2025** are **extrapolations** of a linear trend; real‑world shocks (policy, epidemics, conflict, measurement revisions) can cause deviations.

---

## 🗂️ Project Structure

```
.
├── Nigeria_life_mort.ipynb               # Main analysis notebook
├── Data_Extract_From_Health_Nutrition_and_Population_Statistics.xlsx  # World Bank export (external)
├──cleaned_data.csv                       # cleaned wide long format
├──merged_data.csv                        # Indicators in seperate columns
└── README.md                             # This file
```

---

## 🛠️ Environment

- Python 3.x
- pandas, numpy
- matplotlib, seaborn
- scikit‑learn
- Jupyter Notebook / JupyterLab

Install (example):

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

---

## ▶️ Reproducibility

1. Place the World Bank Excel file at the project root (as used in the notebook).
2. Open and run `Nigeria_life_mort.ipynb` top‑to‑bottom.
3. Plots: the notebook generates **Seaborn regression plots (lmplot)** for each indicator vs Year and a **correlation heatmap**.
4. Models: simple & multiple linear regressions with `train_test_split(..., shuffle=False)` and evaluation via **MAE**, **MSE/RMSE**, **R²**.

---

## ✅ Next Steps / Ideas

- Use **time‑series aware CV** (e.g., `TimeSeriesSplit`) and compare **Walk‑Forward Validation**.
- Try **feature scaling**, **lag features** (e.g., expenditure/physicians lagged 1–5 years), and **differencing** to reduce spurious correlations driven by concurrent trends.
- Explore **non‑linear** fits (polynomial terms in Year), **regularized** models (Ridge/Lasso/ElasticNet) to handle collinearity.
- Add macro covariates (GDP per capita, education, sanitation, immunization coverage) and perform **feature selection**.
- Include **residual diagnostics** (autocorrelation, normality, heteroscedasticity) and **prediction intervals** around forecasts.

---

## 📚 Citation

World Bank. (2024). *Health, Nutrition and Population Statistics*.  
Retrieved from [https://databank.worldbank.org/source/health-nutrition-and-population-statistics](https://databank.worldbank.org/source/health-nutrition-and-population-statistics)
---

## Author

**Lawal Ademola Faruq**  
Data Enthusiast | Mathematician | Learning & Growing 
Let’s connect:
[LinkedIn](https://www.linkedin.com/in/adlawzay/)  
[GitHub](https://github.com/adlawzay)  
[Portfolio](https://adlawzay.vercel.app)