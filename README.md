# Heart Disease Prediction

A machine learning project that predicts whether a patient has heart disease or a normal heart using Logistic Regression classification.

## Overview

This project implements a predictive model to classify patients as having either **defective heart** or **normal heart** based on medical parameters. The model uses Logistic Regression to achieve this binary classification task.

## Dataset

The project uses the **Heart Disease dataset** which contains medical measurements from patients including:
- Age
- Sex
- Chest pain type
- Resting blood pressure
- Cholesterol levels
- Fasting blood sugar
- ECG results
- Maximum heart rate achieved
- Exercise induced angina
- And other cardiovascular health indicators

## Features

- **Data Loading & Exploration**: Load and analyze the heart disease dataset
- **Data Preprocessing**: Check for missing values and understand data distribution
- **Data Splitting**: Split data into training (80%) and testing (20%) sets with stratification
- **Model Training**: Train a Logistic Regression classifier
- **Model Evaluation**: Calculate accuracy on both training and test data
- **Prediction System**: Make predictions on new patient data

## Project Structure

```
Heart-Disease-Prediction/
├── README.md
├── Untitled3.ipynb          # Main Jupyter notebook
├── heart.csv                # Dataset file
└── requirements.txt         # Python dependencies
```

## Installation

### Prerequisites
- Python 3.7 or higher
- pip or conda package manager

### Setup

1. Clone the repository:
```bash
git clone https://github.com/satyamr814/Heart-Disease-Prediction-.git
cd Heart-Disease-Prediction
```

2. Create a virtual environment (optional but recommended):
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install required dependencies:
```bash
pip install -r requirements.txt
```

## Dependencies

- **numpy**: Numerical computing and array operations
- **pandas**: Data manipulation and analysis
- **scikit-learn**: Machine learning algorithms and metrics
  - LogisticRegression: Classification model
  - train_test_split: Data splitting utility
  - accuracy_score: Model evaluation metric

## Usage

### Running the Notebook

1. Launch Jupyter Notebook:
```bash
jupyter notebook
```

2. Open `Untitled3.ipynb` and run all cells sequentially

### Making Predictions

The notebook includes a prediction system where you can input patient data:

```python
input_data = (61, 1, 0, 148, 203, 0, 1, 161, 0, 0, 2, 1, 3)
# Convert to numpy array and reshape
input_data_as_numpy_array = np.asarray(input_data)
input_data_reshaped = input_data_as_numpy_array.reshape(1, -1)

# Get prediction
prediction = model.predict(input_data_reshaped)

# Output: 0 = Normal Heart, 1 = Defective Heart
```

## Model Performance

The model achieves the following performance metrics:

- **Training Data Accuracy**: Calculated during training phase
- **Test Data Accuracy**: Evaluated on unseen test data

(Note: Specific accuracy values are generated when the notebook is executed)

## Target Variable

- **0** → NORMAL HEART
- **1** → DEFECTIVE HEART (Heart Disease Present)

## Methodology

1. **Data Exploration**: Understand dataset shape, data types, and missing values
2. **Feature-Target Separation**: Separate features (X) from target variable (Y)
3. **Train-Test Split**: Divide data into training and test sets with stratification
4. **Model Training**: Train Logistic Regression classifier on training data
5. **Evaluation**: Assess model accuracy on both training and test datasets
6. **Prediction**: Use the trained model to predict on new patient data

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request or open an Issue.

## License

This project is open source and available under the MIT License.

## Author

**Satyam** - [GitHub Profile](https://github.com/satyamr814)

## Disclaimer

This model is for educational purposes only. It should not be used for actual medical diagnosis without proper validation by healthcare professionals. Always consult with qualified medical practitioners for health concerns.

## Future Improvements

- Implement additional machine learning models (Random Forest, SVM, Neural Networks)
- Perform hyperparameter tuning to optimize model performance
- Add cross-validation for more robust evaluation
- Create a web interface for easy prediction input
- Perform feature importance analysis
- Implement data visualization (confusion matrix, ROC curves, etc.)

## References

- Scikit-learn Documentation: https://scikit-learn.org/
- Pandas Documentation: https://pandas.pydata.org/
- NumPy Documentation: https://numpy.org/

---

**Last Updated**: April 2026
