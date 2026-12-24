# 🛒 Superstore Sales Prediction 

## 📌 Overview
This project uses **Linear Regression** to predict `Sales` from the `Quantity` and `Discount` columns of the Superstore dataset.

## 🎯 Objective
- Load and explore the dataset
- Check for missing and duplicate values
- Train a Linear Regression model
- Evaluate the model using MAE and R² Score

## 📂 Dataset
| Detail | Value |
|---|---|
| File | `Superstore.csv` |
| Rows | 9,994 |
| Columns | 21 |
| Missing values | 0 |
| Duplicate rows | 0 |

- **Features (X):** `Quantity`, `Discount`
- **Target (y):** `Sales`

## 🛠️ Tools & Libraries
- 🐍 Python
- 🐼 Pandas
- 🤖 Scikit-learn
- 📓 Google Colab / Jupyter Notebook

## ⚙️ Workflow
1. **Data loading:** read the CSV with `windows-1252` encoding
2. **Exploration:** `head()`, `tail()`, `shape`, `info()`
3. **Data checking:** `isnull().sum()` and `duplicated()`
4. **Train-test split:** 75% training (7,495 rows), 25% testing (2,499 rows), `random_state=42`
5. **Model training:** `LinearRegression()`
6. **Evaluation:** MAE, R² Score, and actual vs predicted comparison

## 📊 Results
| Metric | Score |
|---|---|
| Mean Absolute Error (MAE) | 274.01 |
| R² Score | 0.035 |

### 🔍 Sample Predictions
| Actual Sales | Predicted Sales |
|---:|---:|
| 563.81 | 229.68 |
| 36.67 | 123.63 |
| 37.30 | 147.25 |
| 212.06 | 164.85 |
| 171.29 | 176.66 |

## 💡 Conclusion
The R² score of 0.035 shows that `Quantity` and `Discount` explain only about 3.5% of the variation in sales on the test data. These two features alone are not enough for accurate prediction.

## 🚀 Future Improvements
- Add features such as `Category`, `Sub-Category`, `Region` and `Segment` using encoding
- Try Decision Tree or Random Forest models

## ▶️ How to Run
1. Clone this repository
2. Install the libraries: `pip install pandas scikit-learn notebook`
3. Open `ML_TASK1.ipynb`
4. In Google Colab, upload `Superstore.csv` to `/content/`. To run locally, change the path to `"Superstore.csv"`
5. Run all cells
