# 🏥 Medical Insurance Cost Prediction

This project focuses on building a **regression model** to accurately **predict individual medical insurance costs** based on key factors like **age, BMI, smoking status, and region**.

## 🎯 Project Goal

The primary objective is to use a Machine Learning model to analyze how different personal and demographic factors contribute to the variation in medical insurance charges. The outcome is a model that provides reliable cost forecasts.

---

## 🛠️ Technologies Used

The entire analysis and model training are conducted in Python using a Jupyter Notebook.

* **Pandas & Numpy:** For data loading, cleaning, and numerical operations.
* **Scikit-learn (Sklearn):** For implementing and evaluating various **regression models** (e.g., Random Forest, Linear Regression).
* **Seaborn & Matplotlib:** For data visualization and exploratory data analysis (EDA).

---

## 📈 Methodology

The `Medical Insurance Cost Dataset.ipynb` notebook follows these steps:

1.  **Data Preprocessing:** Cleaning the dataset, handling outliers, and transforming categorical variables (like gender and smoking status) into a numerical format using encoding.
2.  **Exploratory Data Analysis (EDA):** Visualizing the distribution of features and their correlation with the final insurance cost.
3.  **Model Training:** Training multiple regression algorithms to predict the continuous cost variable.
4.  **Model Evaluation:** Assessing the prediction accuracy of the models using metrics like the **R-squared ($R^2$) Score** to select the best predictor (which was found to be **Random Forest**).

---

## 🚀 How to Run

1.  Clone this repository or download the `.ipynb` file.
2.  Open [Jupyter Notebook](https://jupyter.org/install) or [Google Colab](https://colab.research.google.com/) on your system.
3.  Open the `Medical Insurance Cost Dataset.ipynb` file and run the cells.
