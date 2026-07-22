# Startup Success Prediction using Machine Learning

## 📌 Project Overview

This project uses Machine Learning techniques to analyze startup data and predict whether a startup is likely to succeed or exit. The notebook performs data preprocessing, feature engineering, model training, evaluation, and clustering analysis.

## 📂 Project Structure

```
├── ml_intern.ipynb              # Main Jupyter Notebook
├── startup_valuation_dataset.xlsx   # Dataset (required)
└── README.md                    # Project documentation
```

## 🎯 Objectives

- Load and preprocess startup valuation data.
- Clean missing and unwanted data.
- Encode categorical variables.
- Train a Random Forest Classification model.
- Evaluate prediction performance.
- Perform clustering using K-Means.
- Analyze startup characteristics.

## 🛠 Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Scikit-learn

## 📚 Machine Learning Algorithms

### Classification
- Random Forest Classifier

### Clustering
- K-Means Clustering

## ⚙ Data Preprocessing

The notebook performs the following preprocessing steps:

- Remove unnecessary columns
- Handle missing values
- Encode categorical variables
- Feature selection
- Standardization (where required)

## 📈 Model Evaluation

The classification model is evaluated using:

- Accuracy Score
- Classification Report
- Confusion Matrix (if implemented)

For regression (if used):

- Mean Squared Error (MSE)
- R² Score

## 🚀 How to Run

1. Clone this repository.

```bash
git clone https://github.com/your-username/startup-success-prediction.git
```

2. Install required libraries.

```bash
pip install pandas numpy scikit-learn openpyxl jupyter
```

3. Place the dataset file:

```
startup_valuation_dataset.xlsx
```

in the project directory.

4. Open the notebook.

```bash
jupyter notebook
```

5. Run all cells sequentially.

## 📊 Dataset

The project expects an Excel dataset named:

```
startup_valuation_dataset.xlsx
```

The dataset should contain startup-related information such as:

- Country
- Industry
- Startup details
- Financial information
- Exit status (Target)

## 📌 Features

- Data Cleaning
- Feature Encoding
- Machine Learning Classification
- Performance Evaluation
- Startup Clustering
- Easy-to-understand workflow

## 📷 Output

The notebook generates:

- Cleaned dataset
- Model accuracy
- Classification report
- Cluster assignments
- Prediction results

## 🔮 Future Improvements

- Hyperparameter tuning
- Cross-validation
- Feature importance visualization
- Web application using Flask or Streamlit
- Deployment on cloud platforms

## 👨‍💻 Author

**Ashok Kubendiran**

BE Computer Science and Engineering (AI & ML)

## 📄 License

This project is intended for educational and academic purposes.
