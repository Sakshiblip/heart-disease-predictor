[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Sakshiblip/heart-disease-predictor/blob/main/heart_disease_predictor.ipynb)


# AI in Healthcare: Building a Life-Saving Heart Disease Predictor 🩺

This repository contains a machine learning project dedicated to the early detection of cardiovascular diseases. By analyzing clinical parameters and patient medical history, this project implements a diagnostic tool designed to predict the likelihood of heart disease with high accuracy.

## 📌 Project Overview
The primary objective of this project is to leverage Artificial Intelligence to assist in medical decision-making. It follows a rigorous data science workflow, including medical data cleaning, handling sparse features, and implementing robust classification algorithms to identify high-risk patients.

## 🚀 Key Features
* **Medical Data Preprocessing:** Advanced handling of missing values using `SimpleImputer` and standardizing clinical measurements.
* **Feature Engineering:** Implementation of `OneHotEncoder` for categorical variables and `StandardScaler` for numerical scaling (Age, Cholesterol, Heart Rate).
* **Exploratory Data Analysis (EDA):** In-depth visualization of risk factors such as chest pain types, blood pressure levels, and their correlation with heart disease.
* **Predictive Modeling:** Training and evaluating classification models to distinguish between healthy individuals and those at risk.
* **Performance Metrics:** Detailed evaluation using **Classification Reports** (Precision, Recall, F1-Score) and **Confusion Matrices** to minimize false negatives in a healthcare context.

## 🛠️ Tech Stack
* **Language:** Python 3.x
* **Libraries:**
    * `Scikit-learn`: Machine learning, preprocessing, and model evaluation.
    * `Kagglehub`: Streamlined dataset acquisition.
    * `Pandas` & `NumPy`: For medical data structures and numerical operations.
    * `Matplotlib` & `Seaborn`: Clinical data visualization.
    * `SciPy`: Handling sparse matrices and complex data transformations.

## 📊 Analysis Workflow
1.  **Data Acquisition:** Automated dataset fetching using `kagglehub`.
2.  **Clinical EDA:** Visualizing the distribution of target classes and identifying key biometric indicators.
3.  **Preprocessing Pipeline:** Applying `hstack` to combine numerical and encoded categorical features efficiently.
4.  **Model Training:** Splitting the data into training and testing sets to validate predictive power.
5.  **Evaluation:** Analyzing model performance to ensure reliability for medical classification tasks.

## 📂 Dataset
The project utilizes comprehensive heart disease datasets (often sourced from Cleveland, Hungary, and UCI repositories) containing patient attributes such as:
* **Age & Sex**
* **Chest Pain Type (CP)**
* **Resting Blood Pressure (trestbps)**
* **Serum Cholesterol (chol)**
* **Maximum Heart Rate Achieved (thalach)**
* **Exercise Induced Angina**

## 📖 How to Use
1.  **Clone the Repo:**
    ```bash
    git clone [https://github.com/your-username/heart-disease-predictor.git](https://github.com/your-username/heart-disease-predictor.git)
    ```
2.  **Install Dependencies:**
    ```bash
    pip install pandas numpy matplotlib seaborn scikit-learn kagglehub scipy
    ```
3.  **Run the Notebook:**
    Open `heart_disease_predictor.ipynb` in Google Colab or Jupyter Notebook to view the diagnostic analysis and model results.

---
*Developed as part of a Data Science exploration into AI in Healthcare and Predictive Medicine.*
