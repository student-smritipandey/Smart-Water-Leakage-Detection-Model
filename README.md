# 💧 Smart Pipeline Monitoring Dashboard

**Smart Pipeline Monitoring Dashboard is a deployed AI-powered web application for water pipeline monitoring. It integrates multiple ML/DL models to detect water leaks, predict failures, identify anomalies, provide maintenance recommendations, and forecast sensor trends.**

This project aims to reduce water wastage, improve efficiency, and enable predictive maintenance for pipeline networks.

# Modules in the Dashboard
1. 🚨 Leak Prediction

Detects pipeline leaks based on sensor readings.

Input Features:

Pressure (PSI), Flow Rate (L/s), Temperature (°C), Vibration (Hz), RPM, Operational Hours, Latitude, Longitude, Location Code.

Output:

⚠️ Leak Detected! Immediate Action Required.

✅ No Leak Detected.

2. 🛠 Predictive Maintenance

Predicts failure risk score to schedule servicing before breakdowns.

Input: Pressure, Flow Rate, Temperature, Vibration, RPM, Operational Hours.

Output:

Failure Risk Score (0–1 or percentage).

3. 🔍 Anomaly Detection

Detects abnormal sensor readings using Isolation Forest.

Helps identify unusual behavior that may lead to leaks/failures.

Output:

⚠️ Anomaly Detected!

✅ No Anomaly Found.

4. 💡 Recommendations

Provides AI-based maintenance and optimization suggestions.

Inputs: Leakage Flag, Anomaly Flag, Flow Rate, Pressure, Operational Hours, Temperature, Vibration.

Output: Actionable maintenance recommendations.

5. 📈 LSTM Forecasting

Forecasts pipeline sensor readings using an LSTM model.

Helps in predictive monitoring & trend analysis.

Input: Sequence of past readings.

Output: Forecasted sensor values.

# How to Use

Launch the app in your browser (deployed or localhost).

Select a model from the sidebar:

Leak Prediction

Predictive Maintenance

Anomaly Detection

Recommendations

LSTM Forecasting

Enter sensor readings into the input fields.

Click the respective button to get real-time predictions.

# Tech Stack

Frontend: Streamlit (interactive dashboard)

Models:

Random Forest (Leak Prediction & Maintenance)

Isolation Forest (Anomaly Detection)

LSTM (Forecasting)

Custom Recommendation Engine

Libraries: scikit-learn, TensorFlow/Keras, pandas, numpy

# Project Benefits

✅ Detect leaks early to reduce water wastage

✅ Improve operational efficiency with predictive maintenance

✅ Detect anomalies in real-time for safety

✅ Get intelligent recommendations for better decision-making

✅ Forecast future trends for planning and optimization
