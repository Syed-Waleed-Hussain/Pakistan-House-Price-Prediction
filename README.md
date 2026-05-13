# House Price Prediction (Pakistan Real Estate) 🏡🇵🇰

A Machine Learning project that predicts real estate prices in Pakistan based on property features such as size, number of bedrooms, and location. This project leverages a robust preprocessing pipeline and an ensemble learning model to ensure high accuracy.

## 📌 Overview
Predicting property prices can be highly non-linear due to location-based trends and varying property sizes. This project tackles the problem using the **Zameen.com Property Dataset** to predict house prices using a **Gradient Boosting Regressor**. 

A complete data pipeline is implemented to handle automatic feature scaling and categorical encoding, making the model production-ready and immune to data leakage.

## 🛠️ Tech Stack & Libraries
* **Language:** Python
* **Data Manipulation:** `pandas`, `numpy`
* **Machine Learning:** `scikit-learn` (Pipelines, ColumnTransformer, Gradient Boosting)
* **Data Visualization:** `matplotlib`, `seaborn`

## 📊 Dataset
The dataset used is based on Pakistan's real estate market (Zameen.com) sourced from Kaggle.
* **Features Used:** `Area` (Size), `Bedrooms`, `Location`
* **Target Variable:** `Price`

*(If using a specific Kaggle link, add it here: [Dataset Link](insert_link_here))*

## ⚙️ Model & Methodology
1. **Smart Feature Engineering:** Automatic separation of numeric and categorical features.
2. **Preprocessing Pipeline:** * `StandardScaler` for continuous numerical features (Area, Bedrooms).
   * `OneHotEncoder` for categorical variables (Location) with dynamic unknown handling.
3. **Model:** **Gradient Boosting Regressor** (`n_estimators=100`, `learning_rate=0.1`).
4. **Evaluation Metrics:** Evaluated using Mean Absolute Error (**MAE**) and Root Mean Squared Error (**RMSE**).

## 🚀 How to Run the Project Locally

1. **Clone the repository:**
   ```
   git clone [https://github.com/](https://github.com/)[Syed-Waleed-Hussain]/[Pakistan-House-Price-Prediction].git
   ```
Navigate to the project directory:

```
cd [Pakistan-House-Price-Prediction]
```
Install the required dependencies:

```
pip install pandas numpy scikit-learn matplotlib seaborn
```
Run the Jupyter Notebook or Python Script:
```
jupyter notebook house_price_prediction.ipynb
```
### OR
```
python main.py
```
## 📈 Results & Visualizations
The model's predictions closely align with the actual property prices. A scatter plot comparing the Actual vs. Predicted Prices with a reference line is included in the project to visually evaluate the model's performance.


🔮 Future Scope
Web App Deployment: Building an interactive UI using Streamlit where users can input city, size, and bedrooms to get an instant price estimate.

Hyperparameter Tuning: Implementing GridSearchCV to further optimize the Gradient Boosting parameters.

Author: Syed Waleed

GitHub: @Syed-Waleed-Hussain
