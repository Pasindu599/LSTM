# LSTM Stock Price Prediction

A machine learning project that uses Long Short-Term Memory (LSTM) neural networks to predict Microsoft stock prices based on historical data.

## 📊 Project Overview

This project implements a time series prediction model using LSTM networks to forecast stock prices. The model learns patterns from historical Microsoft stock data (2013-2018) and makes predictions for future price movements.

### Key Features

- **LSTM Architecture**: Uses recurrent neural networks for sequence modeling
- **Sliding Window**: 60-day lookback window for feature engineering
- **Data Preprocessing**: Standardization and scaling for optimal model performance
- **Visualization**: Comprehensive plotting of actual vs predicted prices
- **Real-time Prediction**: Capability to make predictions on new data

## 🏗️ Project Structure

```
LSTM/
├── test.ipynb              # Main Jupyter notebook with complete implementation
├── MicrosoftStock.csv      # Historical Microsoft stock data (2013-2018)
├── requirements.txt        # Python dependencies
├── README.md              # This file
└── venv/                  # Virtual environment
```

## 📈 Data Description

The dataset contains Microsoft stock data from 2013 to 2018 with the following features:

- **Date**: Trading date
- **Open**: Opening price
- **High**: Highest price of the day
- **Low**: Lowest price of the day
- **Close**: Closing price (target variable)
- **Volume**: Trading volume
- **Name**: Stock symbol (MSFT)

## 🚀 Installation & Setup

### Prerequisites

- Python 3.8+
- pip (Python package installer)

### Installation Steps

1. **Clone or download the project**

   ```bash
   # Navigate to your project directory
   cd /path/to/LSTM
   ```

2. **Create and activate virtual environment**

   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**

   ```bash
   pip install -r requirements.txt
   ```

4. **Launch Jupyter Notebook**
   ```bash
   jupyter notebook
   ```

## 📋 Dependencies

The project requires the following Python packages:

- `tensorflow` - Deep learning framework
- `pandas` - Data manipulation and analysis
- `matplotlib` - Data visualization
- `scikit-learn` - Machine learning utilities
- `numpy` - Numerical computing
- `seaborn` - Statistical data visualization

## 🔧 Usage

### Running the Model

1. **Open the notebook**

   ```bash
   jupyter notebook test.ipynb
   ```

2. **Execute cells sequentially**
   - Data loading and exploration
   - Data preprocessing and feature engineering
   - Model building and training
   - Prediction and visualization

### Model Architecture

The LSTM model consists of:

- **Input Layer**: 60 time steps with 1 feature (close price)
- **LSTM Layer 1**: 64 units with return sequences
- **LSTM Layer 2**: 64 units without return sequences
- **Dense Layer**: 128 units with ReLU activation
- **Dropout Layer**: 50% dropout for regularization
- **Output Layer**: 1 unit for price prediction

### Training Parameters

- **Optimizer**: Adam
- **Loss Function**: Mean Absolute Error (MAE)
- **Metrics**: Root Mean Squared Error (RMSE)
- **Epochs**: 20
- **Batch Size**: 32
- **Train/Test Split**: 95%/5%

## 📊 Methodology

### Data Preprocessing

1. **Data Loading**: Load Microsoft stock data from CSV
2. **Feature Selection**: Focus on closing prices for prediction
3. **Data Scaling**: Standardize data using StandardScaler
4. **Train/Test Split**: 95% for training, 5% for testing

### Feature Engineering

1. **Sliding Window**: Create 60-day lookback windows
2. **Sequence Creation**: Each sample contains 60 previous prices
3. **Target Creation**: Predict the next day's closing price

### Model Training

1. **Data Reshaping**: Convert to 3D format for LSTM input
2. **Model Compilation**: Configure optimizer and loss function
3. **Training**: Fit model on training data
4. **Prediction**: Generate predictions on test data

### Evaluation

1. **Inverse Scaling**: Convert predictions back to original scale
2. **Visualization**: Plot actual vs predicted prices
3. **Performance Metrics**: MAE and RMSE evaluation

## 📈 Results

The model demonstrates:

- **Learning Capability**: Captures temporal patterns in stock data
- **Prediction Accuracy**: Reasonable predictions on test data
- **Visualization**: Clear comparison between actual and predicted prices

## 🔮 Making New Predictions

To make predictions on new data:

```python
# Get last 60 days of data
last_60_days = data.tail(60)
new_df = last_60_days["close"]

# Scale the data
scaled_new_data = scaler.transform(new_df.values.reshape(-1, 1))

# Create prediction input
X_new = scaled_new_data.reshape(1, 60, 1)

# Make prediction
prediction = model.predict(X_new)
prediction = scaler.inverse_transform(prediction)
```

## ⚠️ Important Notes

### Limitations

- **Historical Data Only**: Model is trained on past data (2013-2018)
- **Single Stock**: Currently focused on Microsoft stock
- **Price Only**: Uses only closing prices, not other features
- **Market Conditions**: May not perform well in different market conditions

### Best Practices

- **Regular Retraining**: Update model with new data periodically
- **Feature Engineering**: Consider adding more features (volume, technical indicators)
- **Cross-validation**: Implement time series cross-validation
- **Ensemble Methods**: Combine multiple models for better predictions

## 🤝 Contributing

Feel free to contribute to this project by:

- Adding new features
- Improving model architecture
- Enhancing visualization
- Adding more stocks or time periods
- Implementing additional evaluation metrics

## 📝 License

This project is for educational purposes. Please ensure compliance with data usage policies when using real stock data.

## 📞 Contact

For questions or suggestions, please open an issue in the project repository.

---

**Disclaimer**: This project is for educational purposes only. Stock predictions should not be used as financial advice. Always consult with financial professionals before making investment decisions.
