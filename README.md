# 💳 Credit Card Fraud Detection using Bagging (Random Forest)

## 📌 Project Overview

This project demonstrates how to build a **Credit Card Fraud Detection System** using the **Bagging Ensemble Learning** technique with a **Random Forest Classifier**. The objective is to classify transactions as either **Fraud** or **Normal** based on transaction-related features.

The project follows a complete Machine Learning pipeline, from data preprocessing to model evaluation and prediction.

---

## 🚀 Features

- Load and explore the dataset
- Perform data preprocessing
- Encode categorical features
- Split the dataset into training and testing sets
- Build a Machine Learning Pipeline
- Train a Random Forest (Bagging) model
- Predict fraudulent transactions
- Evaluate the model using multiple metrics
- Display confusion matrix and ROC curve
- Predict new transactions entered by the user

---

## 📂 Dataset Features

| Feature | Description |
|---------|-------------|
| transaction_id | Unique transaction identifier |
| amount | Transaction amount |
| transaction_hour | Hour of the transaction (0–23) |
| merchant_category | Merchant category |
| foreign_transaction | Whether the transaction is international |
| location_mismatch | Whether the transaction location differs from the user's normal location |
| device_trust_score | Device trust score |
| velocity_last_24h | Number of transactions in the last 24 hours |
| cardholder_age | Cardholder's age |
| is_fraud | Target variable (0 = Normal, 1 = Fraud) |

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## 📊 Machine Learning Pipeline

1. Import Libraries
2. Load Dataset
3. Exploratory Data Analysis (EDA)
4. Data Preprocessing
5. Train-Test Split
6. Feature Encoding
7. Build Machine Learning Pipeline
8. Train Random Forest Classifier
9. Make Predictions
10. Evaluate the Model

---

## 🌲 Why Random Forest?

Random Forest is a **Bagging Ensemble Learning** algorithm.

Instead of relying on a single Decision Tree, Random Forest trains many Decision Trees using different bootstrap samples of the training data. The final prediction is made through **majority voting**, resulting in a more robust and accurate model.

### Benefits of Bagging

- Reduces overfitting
- Improves model stability
- Increases prediction accuracy
- Handles noisy data effectively
- Works well on classification problems

---

## 📈 Evaluation Metrics

The model is evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC Score
- Confusion Matrix
- Classification Report

---

## 🔍 Example Prediction

```python
new_transaction = pd.DataFrame({
    "amount": [5000],
    "transaction_hour": [2],
    "merchant_category": ["Electronics"],
    "foreign_transaction": [1],
    "location_mismatch": [1],
    "device_trust_score": [0.25],
    "velocity_last_24h": [12],
    "cardholder_age": [30]
})

prediction = pipeline.predict(new_transaction)
```

Example Output

```
Prediction: Fraud
Fraud Probability: 96.35%
```

---

## 📁 Project Structure

```
Credit-Card-Fraud-Detection/
│
├── credit_card_fraud_10k.csv
├── Credit_Card_Fraud_Detection.ipynb
├── README.md
└── requirements.txt
```

---

## 📚 What I Learned

Through this project, I learned how to:

- Build a complete Machine Learning pipeline
- Preprocess structured data
- Apply One-Hot Encoding
- Train a Bagging model using Random Forest
- Evaluate classification models
- Interpret confusion matrices and ROC curves
- Predict fraud on new unseen transactions

---

## 🔮 Future Improvements

- Compare with XGBoost (Boosting)
- Implement LightGBM and CatBoost
- Build a Stacking Classifier
- Perform Hyperparameter Tuning
- Deploy the model using Flask or FastAPI
- Create a Streamlit web application

---

## 🤝 Contributing

Contributions, suggestions, and feedback are welcome. Feel free to fork this repository and submit a pull request.

---

## 📄 License

This project is licensed under the MIT License.

---

⭐ If you found this project helpful, consider giving it a star on GitHub!
