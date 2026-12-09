# Bank fraud detection project
# 🏦 Bank Fraud Detection System Using Machine Learning

## 📌 Project Overview

The **Bank Fraud Detection System** is a Python-based machine learning project designed to identify suspicious banking transactions. It analyzes transaction details such as transaction amount, number of transactions, and unusual transaction locations to predict whether a transaction may be fraudulent.

The project uses a **Decision Tree Classifier** algorithm to classify transactions into two categories:
- Legitimate Transaction
- Suspicious/Fraudulent Transaction

This project was developed as a beginner-friendly machine learning project to understand how artificial intelligence and machine learning can help detect financial fraud nd how fraud detection works

## 🎯 Objectives

- To detect suspicious banking transactions.
- To understand the working of machine learning algorithms.
- To analyze transaction patterns.
- To classify transactions using a Decision Tree model.
- To maintain transaction history.
- To create a simple menu-driven fraud detection application.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Pandas | Data handling and analysis |
| Scikit-learn | Machine learning library |
| Decision Tree Classifier | Fraud prediction algorithm |
| Datetime | Recording transaction date and time |

## 💻 Software Requirements

- Python 3.x
- VS Code / PyCharm / IDLE
- Jupyter Notebook (optional)
- Required Python libraries

## 📚 Python Libraries Used

1. **Pandas:** Used to create and manage the transaction dataset.
2. **Scikit-learn:** Used to build and train the machine learning model.
3. **Datetime:** Used to record transaction date and time.

## ⚙️ How I Made This Project

I developed this project using the following steps:

**Step 1: Dataset Creation**

I created a sample dataset containing transaction amounts, number of transactions, unusual location information, and fraud labels.

**Step 2: Data Preparation**

I used Pandas to organize the dataset into features and target values.

**Step 3: Model Training**

I used the Decision Tree Classifier algorithm from Scikit-learn to train the machine learning model.

**Step 4: User Input**

I created a menu-driven interface where users can enter transaction details.

**Step 5: Fraud Prediction**

The trained model analyzes the entered transaction details and predicts whether the transaction should be flagged as suspicious.

**Step 6: Transaction History**

The system stores transaction details and their prediction results so users can view transaction history during the program session.

## 🔄 How the Project Works

1. The user starts the Bank Fraud Detection System.
2. A menu with three options is displayed.
3. The user selects Check New Transaction.
4. The user enters:
   - Transaction amount
   - Number of transactions today
   - Whether the location is unusual
5. The machine learning model processes the input.
6. The Decision Tree Classifier predicts the transaction category.
7. The result is displayed on the screen.
8. The transaction details are stored in transaction history.

## 🧠 Machine Learning Algorithm

**Decision Tree Classifier**

A Decision Tree is a supervised machine learning algorithm that makes predictions using decision rules learned from training data.

In this project, the model uses three input features:

- Amount
- Number of Transactions
- Location Mismatch

The output is:

- 0 = Not flagged as fraudulent
- 1 = Flagged as suspicious

## 🚀 Installation and Execution

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Open the Project Folder

```bash
cd Bank-Fraud-Detection
```

### 3. Install Required Libraries

```bash
pip install pandas scikit-learn
```

### 4. Run the Python Program

```bash
python bank_fraud_detection.py
```

## 📸 Sample Output

```text
====================================
       BANK FRAUD DETECTION
====================================
1. Check New Transaction
2. View Transaction History
3. Exit
====================================

Enter your choice: 1

--- ENTER TRANSACTION DETAILS ---

Enter transaction amount: 100000
Enter number of transactions today: 20
Unusual location? (1=Yes, 0=No): 1

========== TRANSACTION RESULT ==========

WARNING: SUSPICIOUS TRANSACTION!
Further verification is required.

Status: SUSPICIOUS - REVIEW REQUIRED

========================================
```

## ⭐ Features

- Machine learning-based transaction classification.
- Suspicious transaction detection.
- User-friendly menu-driven interface.
- Transaction history.
- Real-time prediction for entered transactions.
- Simple and beginner-friendly Python implementation.

