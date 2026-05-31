# 🚢 Titanic — Exploratory Data Analysis

> A portfolio-grade EDA project uncovering survival patterns from the RMS Titanic passenger dataset.

---

## 📌 Project Overview

This project performs a comprehensive Exploratory Data Analysis (EDA) on the Titanic dataset to identify the demographic, socioeconomic, and situational factors that influenced passenger survival on April 15, 1912.

The analysis follows a structured data science workflow — from raw data ingestion through cleaning, univariate/multivariate analysis, advanced visualisation, and stakeholder-ready insights.

---

## 🗂️ Repository Structure

```
titanic-eda/
│
├── Titanic_EDA_Report.ipynb   # Main Jupyter Notebook (full analysis)
├── README.md   # Project documentation (this file)
|             
└── visuals     # Screenshots of output
```

---

## 🎯 Key Questions Answered

1. What was the overall survival rate?
2. Did passenger class significantly affect survival odds?
3. Was the "Women and children first" protocol actually followed?
4. How did age distribution differ between survivors and non-survivors?
5. Did fare (a proxy for wealth) influence survival?
6. Which embarkation port had the highest survival rate?
7. Did family size affect survival probability?
8. What combination of features best predicts survival?

---

## 📊 Dataset

| Property | Detail |
|---|---|
| **Source** | [Kaggle — Titanic Competition](https://www.kaggle.com/c/titanic) / Seaborn built-in |
| **Rows** | 891 passenger records |
| **Columns** | 15 features |
| **Target Variable** | `survived` (0 = No, 1 = Yes) |

### Feature Glossary

| Feature | Type | Description |
|---|---|---|
| `survived` | Binary | Survival status (0=No, 1=Yes) |
| `pclass` | Ordinal | Ticket class (1=1st, 2=2nd, 3=3rd) |
| `sex` | Categorical | Passenger gender |
| `age` | Continuous | Age in years |
| `sibsp` | Discrete | # Siblings/Spouses aboard |
| `parch` | Discrete | # Parents/Children aboard |
| `fare` | Continuous | Passenger fare (GBP) |
| `embarked` | Categorical | Port of embarkation (C/Q/S) |
| `deck` | Categorical | Deck level (A–G) |
| `alone` | Boolean | Travelling alone? |

---

## 🔧 Tech Stack

| Tool | Purpose |
|---|---|
| Python 3.10+ | Core language |
| Pandas | Data manipulation & cleaning |
| NumPy | Numerical operations |
| Matplotlib | Base plotting |
| Seaborn | Statistical visualisations |
| Jupyter Notebook | Interactive analysis environment |

---

## ⚙️ Installation & Setup

### 1. Clone the repository
```bash
git clone https://github.com/your-username/titanic-eda.git
cd titanic-eda
```

### 2. Create a virtual environment (recommended)
```bash
python -m venv venv
source venv/bin/activate        # macOS/Linux
venv\Scripts\activate           # Windows
```

### 3. Install dependencies
```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### 4. Launch the notebook
```bash
jupyter notebook Titanic_EDA_Report.ipynb
```

> **No data download needed** — the dataset loads automatically via `sns.load_dataset('titanic')`.

---

## 📈 Analysis Workflow

```
Data Loading → Data Cleaning → Feature Engineering
     ↓               ↓                  ↓
  Shape/Types   Missing Values      Age Bands
  describe()    Outlier Capping     Family Size
  First/Last    Duplicates          Fare Quartile
                     ↓
         Univariate Analysis
    (Histograms, Boxplots, Countplots)
                     ↓
      Bivariate & Multivariate Analysis
   (Heatmaps, Grouped Bars, Crosstabs)
                     ↓
       10 Advanced Visualisations
    (KDE, Violin, FacetGrid, Pairplot)
                     ↓
     Insights → Recommendations → Next Steps
```

---

## 💡 Top Findings

- **Overall survival rate: 38.4%** — nearly 2 in 3 passengers perished.
- **Gender was the strongest predictor** — Female: ~74% survival vs Male: ~19%.
- **Class mattered enormously** — 1st class (~63%) vs 3rd class (~24%).
- **Children under 12 survived at ~58%** — the "children first" protocol was partially followed.
- **Higher fare = higher survival** — top-quartile passengers survived at nearly double the rate of the lowest quartile.
- **Solo travellers fared worse (~30%)** than those travelling with small families (~51%).
- **Cherbourg passengers had the highest survival rate (~55%)**, driven by the higher proportion of 1st-class boarders.

---

## 🚀 Next Steps

| Step | Description | Suggested Method |
|---|---|---|
| Predictive Modelling | Build a survival classifier | Logistic Regression, Random Forest, XGBoost |
| Feature Importance | Quantify which features drive predictions | SHAP values |
| Hyperparameter Tuning | Optimise model performance | GridSearchCV / Optuna |
| Class Imbalance | Handle 62/38 split | SMOTE, class_weight |
| Deployment | Serve model as an API | FastAPI + Docker |

---

## ⚠️ Limitations

- 77% of **deck data was missing** — excluded from major analysis.
- Dataset covers **891 of ~2,224 total passengers** — may not perfectly represent the full population.
- **Correlation ≠ causation** — confounding variables exist (e.g. cabin location, evacuation crew decisions).
- Historical records from 1912 may contain reporting inaccuracies.

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).

---

## 🙋 Author

**Senior Data Analyst**
- Built for portfolio demonstration and stakeholder presentation
- Dataset credit: [Kaggle Titanic Competition](https://www.kaggle.com/c/titanic)

---

*"Data is not just numbers. Each row in this dataset represents a human life — and the patterns here carry lessons about equity, safety, and humanity that remain relevant today."*
