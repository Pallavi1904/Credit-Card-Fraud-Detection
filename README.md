# 💳 Credit Card Fraud Detection and Risk Analysis Using Machine Learning

## 📌 Project Overview

Credit Card Fraud Detection and Risk Analysis is a Machine Learning project designed to identify fraudulent credit card transactions and analyze transaction patterns using Python.

The project uses Exploratory Data Analysis (EDA), data preprocessing, data visualization, and classification algorithms to distinguish between legitimate and fraudulent transactions.

It implements **Random Forest Classifier** and **Logistic Regression** to predict fraudulent transactions and compares their performance using various evaluation metrics.

## 🎯 Objectives

- Analyze credit card transaction patterns.
- Identify fraudulent and legitimate transactions.
- Perform Exploratory Data Analysis (EDA).
- Visualize fraud patterns based on transaction amount, bank, card type, category, and location.
- Build machine learning models for fraud detection.
- Compare classification algorithms.
- Evaluate model performance using standard metrics.

## 📂 Dataset Information

The dataset contains 1,000 credit card transaction records and 14 attributes.

**Dataset Features:**

| Column | Description |
|---|---|
| Transaction ID | Unique transaction identifier |
| Customer Name | Name of the customer |
| Merchant Name | Name of the merchant |
| Transaction Date | Date of transaction |
| Transaction Amount (INR) | Transaction amount |
| Fraud Risk | Fraud risk category |
| Fraud Type | Type of fraud |
| State | Customer state |
| Card Type | Type of credit card |
| Bank | Bank associated with transaction |
| IsFraud | Target variable (0 or 1) |
| Fraud Score | Fraud risk score |
| Transaction Category | Transaction category |
| Merchant Location | Transaction location |

**Target Variable:**
- `0` – Legitimate Transaction
- `1` – Fraudulent Transaction

**Dataset Distribution:**
- Total Transactions: 1,000
- Legitimate Transactions: 714
- Fraudulent Transactions: 286

## 🛠️ Technologies Used

- **Programming Language:** Python
- **Development Environment:** Jupyter Notebook
- **Data Manipulation:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-learn
- **Model Saving:** Joblib

## 🤖 Machine Learning Algorithms

### 1. Random Forest Classifier
An ensemble learning algorithm that combines multiple decision trees to classify transactions as fraudulent or legitimate.

### 2. Logistic Regression
A supervised classification algorithm used to estimate the probability of a transaction being fraudulent.

## 📊 Exploratory Data Analysis

The project includes the following visualizations:

- Fraud vs Legitimate Transaction Distribution
- Fraud Percentage Analysis
- Transaction Amount Distribution
- Fraud Analysis by Transaction Category
- Fraud Analysis by Card Type
- Fraud Analysis by Bank
- Fraud Analysis by Merchant Location
- Fraud Score Distribution
- Correlation Heatmap

## ⚙️ Project Workflow

1. Dataset Collection
2. Data Loading and Understanding
3. Data Cleaning and Preprocessing
4. Exploratory Data Analysis
5. Data Visualization
6. Feature Engineering
7. Feature Selection
8. Train-Test Splitting
9. Feature Scaling and Encoding
10. Machine Learning Model Training
11. Model Evaluation
12. Algorithm Comparison
13. Fraud Prediction
14. Model Saving

## 📈 Model Evaluation Metrics

The trained models are evaluated using:

- **Accuracy:** Measures the overall correctness of predictions.
- **Precision:** Measures how many predicted fraudulent transactions are actually fraudulent.
- **Recall:** Measures how many actual fraudulent transactions are correctly detected.
- **F1-Score:** Balances precision and recall.
- **ROC-AUC:** Measures the model's ability to distinguish between the two classes.

Additional evaluation techniques include:
- Confusion Matrix
- Classification Report
- ROC Curve
- Feature Importance Analysis


## 📁 Project Structure

```text
Credit-Card-Fraud-Detection/
│
├── Dataset/
│
├── ML Model/
│
└── README.md

```








## 🚀 Installation and Execution

### Step 1: Clone the Repository

```bash
git clone https://github.com/your-username/Credit-Card-Fraud-Detection.git
```

### Step 2: Navigate to the Project Directory

```bash
cd Credit-Card-Fraud-Detection
```

### Step 3: Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn joblib jupyter
```

### Step 4: Launch Jupyter Notebook

```bash
jupyter notebook
```

### Step 5: Run the Notebook

Open `Credit_Card_Fraud_Detection.ipynb` and execute all cells sequentially.

## 💡 Key Insights

- Identifies fraudulent and legitimate transaction patterns.
- Analyzes fraud distribution across different transaction categories.
- Examines transaction behavior across banks and card types.
- Identifies important features influencing fraud predictions.
- Compares different machine learning classification algorithms.

## 🔮 Future Enhancements

- Integrate advanced algorithms such as XGBoost and Gradient Boosting.
- Implement SMOTE for handling class imbalance.
- Develop a real-time fraud detection system.
- Build an interactive dashboard using Streamlit.
- Integrate fraud alerts and transaction monitoring.
- Deploy the trained model using Flask or FastAPI.

## 👩‍💻 Author

**Pallavi**

GitHub: [Pallavi1904](https://github.com/Pallavi1904)

---

⭐ If you find this project useful, consider giving the repository a star!


