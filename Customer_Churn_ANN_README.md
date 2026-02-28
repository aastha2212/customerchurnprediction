# 📊 Customer Churn Prediction using Artificial Neural Networks

An **end-to-end Machine Learning project** that predicts customer churn
for a telecom company using an Artificial Neural Network (ANN).

Built with **Pandas, Scikit-learn, and TensorFlow/Keras**, this project
demonstrates data preprocessing, feature engineering, EDA, and model
evaluation.

------------------------------------------------------------------------

## 🎯 Problem Statement

Predict whether a telecom customer will:

-   `0` → Not Churn\
-   `1` → Churn

Churn prediction helps companies identify at-risk customers and improve
retention strategies.

------------------------------------------------------------------------

## 🔍 Key Highlights

-   📊 Comprehensive **Exploratory Data Analysis (EDA)**
-   🧹 Data cleaning & feature engineering
-   🔄 Binary encoding + One-hot encoding
-   🧠 Artificial Neural Network (Keras Sequential model)
-   📈 Model evaluation using confusion matrix & classification report
-   ⚖️ Discussion of class imbalance impact

------------------------------------------------------------------------

## 🛠️ Tech Stack

  Layer                 Technologies
  --------------------- ---------------------
  **Data Processing**   Pandas, NumPy
  **Visualization**     Matplotlib, Seaborn
  **ML Utilities**      Scikit-learn
  **Deep Learning**     TensorFlow / Keras
  **Environment**       Jupyter Notebook

------------------------------------------------------------------------

## 📁 Project Structure

    CustomerChurnPredANN.ipynb   # Full end-to-end workflow
    README.md                    # Project documentation

------------------------------------------------------------------------

## ⚙️ ML Workflow

### 1️⃣ Data Preprocessing

-   Converted categorical variables to numeric
-   Handled `TotalCharges` data type issues
-   Encoded binary and multi-class categorical features
-   Train-test split
-   Converted inputs to `float32` for TensorFlow

### 2️⃣ Model Architecture

-   Input layer (26 features)
-   Dense layer (ReLU)
-   Dense layer (ReLU)
-   Output layer (Sigmoid)

Loss Function: `binary_crossentropy`\
Optimizer: `Adam`

------------------------------------------------------------------------

## 📈 Model Performance

-   **Accuracy:** \~80%
-   Strong performance on non-churn class
-   Lower recall for churn class due to class imbalance

> Accuracy alone is not sufficient for imbalanced datasets.

------------------------------------------------------------------------

## 📚 Key Learnings

-   Handling real-world data type inconsistencies
-   Debugging neural network input shape issues
-   Understanding impact of class imbalance
-   Evaluating models beyond accuracy
-   Building an end-to-end ML pipeline

------------------------------------------------------------------------

## 🚀 Future Improvements

-   Class weighting or SMOTE
-   Threshold tuning
-   ROC-AUC analysis
-   Hyperparameter optimization

------------------------------------------------------------------------

## 👩‍💻 Author

A Machine Learning enthusiast building strong fundamentals in data
preprocessing, neural networks, and end-to-end ML workflows.
