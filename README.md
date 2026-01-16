# Laundry Machine Availability Predictor

## 📌 Project Overview
This project is a **Machine Learning-based application** designed to predict the availability of laundry machines (Washers and Dryers) at a specific time and day. 

The system uses a **Random Forest Classifier** trained on synthetic usage data to determine if a specific machine is likely to be "Running" or "Idle." It includes a user-friendly desktop interface built with **PyQt5**, allowing users to input their desired time and machine to check availability instantly.

## 🚀 Key Features
* **Synthetic Data Generation:** Custom script to generate realistic laundry usage patterns (peaks on weekends, variable durations).
* **Machine Learning Model:** Uses a Random Forest Classifier (wrapped in a MultiOutputClassifier) to predict machine status with high accuracy.
* **Data Preprocessing:** Automated feature engineering (time extraction, categorical encoding) and scaling using `scikit-learn`.
* **Interactive GUI:** A modern, gradient-styled desktop application built with **PyQt5** for real-time predictions.
* **Visual Analytics:** Includes scripts for generating confusion matrices and distribution plots to evaluate model performance.

## 🛠️ Tech Stack
* **Language:** Python 3.x
* **Data Manipulation:** Pandas, NumPy
* **Machine Learning:** Scikit-learn (Random Forest, LabelEncoder, MinMaxScaler)
* **GUI Framework:** PyQt5
* **Visualization:** Matplotlib, Seaborn
* **Model Persistence:** Joblib

## 📂 Project Structure
```bash
├── datageneration.py    # Generates synthetic laundry usage data (CSV)
├── datacleaning.py      # Initial data preprocessing and cleaning logic
├── model_training.py    # Trains the Random Forest model and evaluates performance
├── predicter_ui.py      # Main application entry point (PyQt5 GUI)
├── laundry_usage.csv    # Generated dataset (output of datageneration.py)
├── *.pkl                # Saved models and encoders (generated after training)
└── README.md            # Project documentation
