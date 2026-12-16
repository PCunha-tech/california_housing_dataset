# 🏠 California Housing Price Prediction

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikitlearn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-Data-150458?logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)

A comparative study of **regression algorithms** for predicting the **median house value** of California districts, built with **Python** and **Scikit-Learn**.

Each notebook implements a complete machine learning workflow — data loading, preprocessing pipelines, model training and evaluation with metrics and visualizations — allowing a side-by-side comparison of linear, kernel-based and tree-based models.

---

## 📌 Table of Contents
- [Dataset](#-dataset)
- [Models](#-models)
- [Results](#-results)
- [Methodology](#-methodology)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Tech Stack](#-tech-stack)
- [Author](#-author)

---

## 📊 Dataset

The [California Housing dataset](https://www.kaggle.com/datasets/camnugent/california-housing-prices) is based on the 1990 U.S. Census and contains **20,640 districts** with the following columns:

| Feature | Description |
|---|---|
| `longitude` / `latitude` | Geographic coordinates of the district |
| `housing_median_age` | Median age of the houses |
| `total_rooms` | Total number of rooms |
| `total_bedrooms` | Total number of bedrooms *(207 missing values)* |
| `population` | District population |
| `households` | Number of households |
| `median_income` | Median household income (in tens of thousands of USD) |
| `ocean_proximity` | Categorical: distance to the ocean (`<1H OCEAN`, `INLAND`, `NEAR BAY`, `NEAR OCEAN`, `ISLAND`) |
| **`median_house_value`** | **Target** — median house value (USD) |

---

## 🤖 Models

| Notebook | Algorithm | Highlights |
|---|---|---|
| [`linear_regression_model.ipynb`](linear_regression_model.ipynb) | Linear Regression | Baseline model; V1 vs. V2 with feature engineering |
| [`polynomial-regression_model.ipynb`](polynomial-regression_model.ipynb) | Polynomial Regression (degree 2) + Ridge | Non-linear terms and L2 regularization |
| [`support_vector_regression_model.ipynb`](support_vector_regression_model.ipynb) | Support Vector Regression (RBF kernel) | Feature **and** target scaling |
| [`decision-tree-regression_model.ipynb`](decision-tree-regression_model.ipynb) | Decision Tree Regressor | `max_depth=8` to control overfitting; feature importance |
| [`random-forest-regression_model.ipynb`](random-forest-regression_model.ipynb) | Random Forest Regressor | Ensemble of trees; visualization of individual tree predictions |

---

## 📈 Results

Metrics on the **test set (20% of the data)**, as recorded in the notebooks:

| Model | R² ↑ | MAE ↓ | RMSE ↓ |
|---|:---:|:---:|:---:|
| Linear Regression (V1 – baseline) | 0.638 | $49,767 | $68,950 |
| Linear Regression (V2 – feature engineering)\* | 0.617 | $43,918 | $60,223 |
| Support Vector Regression (RBF) | 0.761 | $36,704 | $56,006 |
| **Random Forest (10 trees)** | **0.800** | **$33,582** | **$51,256** |

\* V2 removes districts with capped values (≥ $500k), so its test set differs from the other models and the metrics are not directly comparable.

> Results for the Decision Tree and Polynomial Regression notebooks can be obtained by running them.

**Key takeaways**
- **Tree-based ensembles** delivered the best performance, capturing non-linear relationships without feature scaling.
- The feature importance charts (Decision Tree and Random Forest) show which variables drive the predictions — income and location-related features are the main candidates.
- Linear models are limited by the non-linear nature of housing prices and by the capped target values.

---

## 🔬 Methodology

1. **Data loading & inspection** — structure, data types and missing values.
2. **Missing value imputation** — `SimpleImputer` (mean / median / most frequent).
3. **Encoding & scaling** — `OneHotEncoder` for `ocean_proximity`; `StandardScaler` for distance-based and linear models.
4. **Pipelines** — `ColumnTransformer` fitted **only on the training set** to prevent data leakage.
5. **Train/test split** — 80/20 with a fixed random seed for reproducibility.
6. **Feature engineering** *(linear & polynomial models)* — `rooms_per_household`, `bedrooms_per_room`, `population_per_household`.
7. **Evaluation** — MAE, MSE, RMSE, R² (and MAPE for SVR), actual vs. predicted plots, residual plots and feature importance charts.

---

## 📁 Project Structure

```
california_housing_dataset/
├── california_housing.csv                    # Dataset
├── linear_regression_model.ipynb             # Linear Regression
├── polynomial-regression_model.ipynb         # Polynomial Regression + Ridge
├── support_vector_regression_model.ipynb     # Support Vector Regression
├── decision-tree-regression_model.ipynb      # Decision Tree Regression
├── random-forest-regression_model.ipynb      # Random Forest Regression
├── requirements.txt                          # Python dependencies
└── README.md
```

---

## 🚀 Getting Started

**1. Clone the repository**
```bash
git clone https://github.com/PCunha-tech/california_housing_dataset.git
cd california_housing_dataset
```

**2. Create and activate a virtual environment**
```bash
python -m venv venv
# Windows
venv\Scripts\activate
# Linux / macOS
source venv/bin/activate
```

**3. Install the dependencies**
```bash
pip install -r requirements.txt
```

**4. Open the notebooks**
```bash
jupyter notebook
```

> ⚠️ Check the dataset path in the `pd.read_csv(...)` call of each notebook and adjust it to the location of `california_housing.csv` on your machine.

---

## 🛠 Tech Stack

- **Python 3.12**
- **pandas** & **NumPy** — data manipulation and numerical computing
- **scikit-learn** — preprocessing, pipelines, models and metrics
- **Matplotlib** & **Seaborn** — data visualization
- **Jupyter Notebook**

---

## 👤 Author

**PCunha-tech** — [GitHub](https://github.com/PCunha-tech)

If you found this project useful, consider giving it a ⭐!
