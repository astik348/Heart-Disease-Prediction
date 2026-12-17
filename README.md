# ❤️ Heart Disease Prediction Using Machine Learning

## 📌 Project Overview
This project predicts the risk of heart disease using Machine Learning. It uses patient health-related information to predict whether a person is at high or low risk of heart disease.

The project includes Exploratory Data Analysis (EDA), Data Preprocessing, Model Training, Model Evaluation, and Deployment using Streamlit.

## 🛠️ Technologies Used
- Python
- Pandas & NumPy
- Matplotlib & Seaborn
- Scikit-learn
- Joblib
- Streamlit
- Jupyter Notebook

## 📊 Machine Learning Workflow

1. **Data Collection:** Loaded the heart disease dataset.
2. **EDA:** Analyzed data using charts, histograms, count plots, box plots and correlation heatmaps.
3. **Data Cleaning:** Handled zero values in Cholesterol and RestingBP.
4. **Data Preprocessing:** Applied One-Hot Encoding using `pd.get_dummies()`.
5. **Feature Scaling:** Used StandardScaler.
6. **Model Training:** Trained and compared five algorithms:
   - Logistic Regression
   - K-Nearest Neighbors (KNN)
   - Naive Bayes
   - Decision Tree
   - Support Vector Machine (SVM)
7. **Model Selection:** Selected the KNN model.
8. **Deployment:** Built an interactive web application using Streamlit.

## 🚀 Features

- User-friendly interface.
- Accepts patient health information.
- Predicts heart disease risk.
- Uses a trained KNN classification model.
- Provides prediction results through Streamlit.

## 📂 Project Structure

```text
Heart-Disease-Prediction/
│
├── app.py
├── Heart_Disease_Prediction.ipynb
├── KNN_heart_model.pkl
├── heart_scaler.pkl
├── heart_columns.pkl
├── requirements.txt
└── README.md
```

## ⚙️ Installation & Setup

**1. Clone the repository**

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

**2. Navigate to the project folder**

```bash
cd Heart-Disease-Prediction
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

**4. Run the Streamlit application**

```bash
streamlit run app.py
```

## 💻 Application

The application allows users to enter health-related details and get a heart disease risk prediction.

## ⚠️ Disclaimer

This project is developed for educational purposes only. It is not intended to replace professional medical advice or diagnosis.

## 👨‍💻 Author

**Astik Sharma**

GitHub: https://github.com/astik348