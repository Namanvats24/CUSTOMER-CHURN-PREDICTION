<div align="center">

# 🏦 Customer Churn Prediction

**A machine learning web app that predicts whether a bank customer is likely to churn, built with an Artificial Neural Network (ANN) and deployed with Streamlit.**

<br>

<a href="https://customer-churn-prediction-wure3pg8uyjuabwsoebxx7.streamlit.app/">
  <img src="https://img.shields.io/badge/🚀_Live_Demo-Open_App-bd93f9?style=for-the-badge&labelColor=282a36" alt="Live Demo" />
</a>

<br><br>

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
<img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white" alt="TensorFlow" />
<img src="https://img.shields.io/badge/Keras-D00000?style=flat-square&logo=keras&logoColor=white" alt="Keras" />
<img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white" alt="Scikit-learn" />
<img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit" />

</div>

---

## 🔗 Live App

👉 **https://customer-churn-prediction-wure3pg8uyjuabwsoebxx7.streamlit.app/**

## 📸 Screenshots

<div align="center">

<img src="screenshot-1.png" width="48%" alt="App inputs" />
<img src="screenshot-2.png" width="48%" alt="App inputs and predict button" />

</div>

## ✨ Features

- Predicts churn probability based on customer demographics and account details
- Built with a TensorFlow/Keras ANN model
- Preprocessing with one-hot encoding, label encoding, and feature scaling
- Trained model and encoders are saved and reused by the app
- Interactive Streamlit UI that gives an instant prediction

## ⚙️ How It Works

1. **Input:** the user enters customer details in the Streamlit app:
   - Geography (country) and Gender
   - Age, Credit Score, Balance and Estimated Salary
   - Tenure (years with the bank) and Number of Products
   - Whether the customer has a credit card and is an active member
2. **Preprocessing:** the data is encoded and scaled using the saved encoders and scaler
3. **Prediction:** after clicking **Predict Churn**, the trained ANN outputs the probability that the customer will leave
4. **Result:** the app shows whether the customer is likely to churn

## 🛠️ Tech Stack

- **Language:** Python
- **Deep Learning:** TensorFlow / Keras
- **ML & Data:** Scikit-learn, Pandas, NumPy
- **Deployment:** Streamlit

## 💻 How to Run Locally

```bash
git clone https://github.com/Namanvats24/CUSTOMER-CHURN-PREDICTION.git
cd CUSTOMER-CHURN-PREDICTION
pip install -r requirements.txt
streamlit run app.py
```

## 👤 Author

**Naman Vats**

[![GitHub](https://img.shields.io/badge/GitHub-Namanvats24-bd93f9?style=flat-square&logo=github&logoColor=white&labelColor=282a36)](https://github.com/Namanvats24)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Naman_Vats-ff79c6?style=flat-square&logo=linkedin&logoColor=white&labelColor=282a36)](https://www.linkedin.com/in/naman-vats-191954340)

---

<p align="center">⭐ If you like this project, give it a star! ⭐</p>
