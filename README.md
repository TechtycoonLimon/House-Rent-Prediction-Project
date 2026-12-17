# House Price Prediction Using Machine Learning

A regression project built around a house-price dataset. This repository preserves the original seven-question coursework workflow and its main implementations: NumPy Batch Gradient Descent, Scikit-Learn preprocessing pipelines, `SGDRegressor`, `LinearRegression`, and the NumPy Normal Equation.

## Project overview

- **Problem:** Predict house prices from property characteristics.
- **Dataset:** House Price Regression Dataset (1,000 rows, 7 input features).
- **Target:** `House_Price`.
- **Approaches:** NumPy Simple Linear Regression, Scikit-Learn regression pipelines, and NumPy Multiple Linear Regression.
- **Evaluation:** RMSE and R².

## Dataset features

| Feature | Description |
|---|---|
| `Square_Footage` | House area in square feet |
| `Num_Bedrooms` | Number of bedrooms |
| `Num_Bathrooms` | Number of bathrooms |
| `Year_Built` | Year the house was built |
| `Lot_Size` | Size of the land/lot |
| `Garage_Size` | Garage size/capacity |
| `Neighborhood_Quality` | Neighborhood quality score/category |
| `House_Price` | Target house price |

## Repository structure

```text
house-price-prediction/
├── data/
│   └── house_price_regression_dataset.csv
├── notebooks/
│   └── House_Price_Prediction.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## Run the project

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/house-price-prediction.git
cd house-price-prediction
```

### 2. Create a virtual environment (recommended)

Windows:

```bash
python -m venv .venv
.venv\Scripts\activate
```

macOS/Linux:

```bash
python -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Open the notebook

Open `notebooks/House_Price_Prediction.ipynb` in Jupyter Notebook, JupyterLab, VS Code, or Google Colab. Run the cells from top to bottom.

The notebook reads the dataset from `data/house_price_regression_dataset.csv`. If you upload the notebook by itself to Google Colab, upload the CSV and update the path in Question 1 if necessary.

## Methods covered

1. Dataset loading and inspection with Pandas
2. Missing-value handling with `SimpleImputer`
3. Train-test split
4. NumPy Simple Linear Regression with Batch Gradient Descent
5. Feature scaling and one-hot encoding with `ColumnTransformer`
6. Scikit-Learn `Pipeline` with `SGDRegressor`
7. Scikit-Learn `Pipeline` with `LinearRegression`
8. Model comparison using RMSE and R²
9. NumPy Multiple Linear Regression using the Normal Equation

## Dataset source

The dataset was supplied with the original coursework. The assignment references the following Kaggle dataset page: [House Price Prediction Dataset](https://www.kaggle.com/datasets/prokshitha/home-value-insights). Please review the source dataset's license and usage terms before redistributing it publicly.

## Notes

- The dataset currently contains 1,000 rows and no missing values. The notebook still includes the requested imputation and missing-column handling workflow.
- `Neighborhood_Quality` is one-hot encoded to follow the assignment specification.
- The notebook uses fixed random states where applicable so the split and sample selection can be reproduced.
- No model score is hard-coded in this README; run the notebook to generate the results in your own environment.
