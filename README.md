# Ethereum Price Prediction 📈

This project focuses on predicting Ethereum (ETH) prices using machine learning techniques. It combines data preprocessing, model training, and a simple web application to visualize predictions.

---

## 🚀 Project Overview

The goal of this project is to build a predictive model that forecasts Ethereum prices based on historical data. The project includes:

- Data preprocessing and feature engineering
- Model training using deep learning (LSTM)
- A deployed web app for predictions and visualization

---

## 📂 Project Structure

```
Prediction-of-ethereum-prices/
│
├── Project Code/
│   ├── app/                  # Web application (Flask)
│   │   ├── app.py           # Main Flask app
│   │   ├── model.py         # Model loading & prediction logic
│   │   ├── model.h5         # Trained model
│   │   ├── scaler.pkl       # Data scaler
│   │   ├── ETH_1H.csv       # Dataset
│   │   ├── target.npy       # Target values
│   │   ├── window.npy       # Input sequences
│   │   ├── static/          # CSS & images
│   │   └── templates/       # HTML files
│   │
│   └── ML_model/            # Model development
│       ├── Ether_ML.ipynb   # Jupyter notebook (training)
│       ├── ETH_1H.csv
│       ├── ETH_day.csv
│       ├── model.h5
│       ├── scaler.pkl
│       ├── target.npy
│       └── window.npy
│
└── README.md
```

---

## 🧠 Model Details

- Model Type: LSTM (Long Short-Term Memory)
- Framework: TensorFlow / Keras
- Input: Historical ETH price data
- Output: Predicted future price values

The model uses time-series windowing to learn patterns from past price movements.

---

## ⚙️ Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/your-username/ethereum-price-prediction.git
cd ethereum-price-prediction
```

### 2. Create a virtual environment (optional but recommended)

```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Running the Application

Navigate to the app directory:

```bash
cd "Project Code/app"
```

Run the Flask app:

```bash
python app.py
```

Then open your browser and go to:

```
http://127.0.0.1:5000/
```

---

## 📊 Features

- Real-time ETH price prediction (based on trained model)
- Visualization of predicted results
- Clean web interface using HTML & CSS
- Pre-trained model for quick deployment

---

## 📄 License

This project is open-source and available under the MIT License.

---

## 💡 Final Note

This project is a strong foundation for time-series forecasting and financial prediction systems. It can be extended into a full production-grade AI system with real-time data and scalable deployment.
