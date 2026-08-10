# 🌸 Iris Flower Classification

A Machine Learning classification project that predicts Iris flower species based on sepal and petal measurements. This project focuses on Exploratory Data Analysis (EDA), data visualization, model training, evaluation, model comparison, and feature selection.

---

## 📌 Project Overview

The Iris dataset contains measurements of Iris flowers belonging to three different species: Setosa, Versicolor, and Virginica.

This project applies Machine Learning classification algorithms to predict the species of an Iris flower using four numerical features:

- Sepal Length
- Sepal Width
- Petal Length
- Petal Width

The project demonstrates a complete Machine Learning workflow, from data exploration and visualization to model evaluation and selection of the best-performing model.

---

## 🎯 Objectives

- Explore and understand the Iris dataset
- Perform Exploratory Data Analysis (EDA)
- Analyze feature relationships and class distribution
- Visualize the dataset using meaningful plots
- Split the dataset into training and testing sets
- Train classification models
- Evaluate model performance
- Compare Logistic Regression and Random Forest
- Analyze confusion matrices
- Identify the most discriminative features
- Select the best-performing model

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## 📂 Project Structure

```text
DataScience-Task1-IrisFlowerClassification/
│
├── images/
│   ├── pairplot.png
│   ├── logistic_confusion_matrix.png
│   ├── random_forest_confusion_matrix.png
│   └── model_accuracy_comparison.png
│
├── Iris_Flower_Classification.ipynb
├── README.md
└── requirements.txt
```

---

## 📊 Data Analysis Workflow

### 1. Dataset Understanding

- Loaded the Iris dataset
- Examined dataset structure and dimensions
- Identified input features and target variable
- Checked class distribution

### 2. Data Cleaning

- Checked for missing values
- Examined statistical summaries
- Verified the dataset structure
- Confirmed balanced class distribution

### 3. Exploratory Data Analysis (EDA)

- Analyzed feature distributions
- Examined relationships between features
- Studied class separation
- Created pairplot visualization

### 4. Train-Test Split

The dataset was divided into:

- **80% Training Data** – 120 samples
- **20% Testing Data** – 30 samples

The split used `random_state=42` and stratification to maintain the class distribution.

### 5. Model Training

Two classification algorithms were implemented:

- Logistic Regression
- Random Forest Classifier

### 6. Model Evaluation

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

---

## 🤖 Machine Learning Models

### Logistic Regression

Logistic Regression was trained to classify the three Iris species based on their measurements.

### Random Forest Classifier

Random Forest was implemented using multiple decision trees to classify the Iris species.

---

## 📈 Model Performance

| Model | Accuracy |
|---|---:|
| Logistic Regression | **96.67%** |
| Random Forest | **90.00%** |

### 🏆 Best Model

**Logistic Regression** achieved the highest accuracy of **96.67%** on the test dataset.

The model correctly classified **29 out of 30 test samples** and was selected as the best-performing model for this project.

---

## 🔍 Confusion Matrix Analysis

### Logistic Regression

- All 10 Setosa samples were correctly classified.
- 9 out of 10 Versicolor samples were correctly classified.
- 1 Versicolor sample was incorrectly classified as Virginica.
- All 10 Virginica samples were correctly classified.

### Random Forest

- All 10 Setosa samples were correctly classified.
- 9 out of 10 Versicolor samples were correctly classified.
- 1 Versicolor sample was incorrectly classified as Virginica.
- 8 out of 10 Virginica samples were correctly classified.
- 2 Virginica samples were incorrectly classified as Versicolor.

---

## ⭐ Feature Selection

Based on the Exploratory Data Analysis and pairplot visualization, **Petal Length** and **Petal Width** appeared to be the most discriminative features for distinguishing the three Iris species.

Setosa showed clear separation from Versicolor and Virginica based on petal measurements. Petal measurements also provided better separation between Versicolor and Virginica compared with sepal measurements.

Therefore, **Petal Length and Petal Width** were identified as the most important features for Iris flower classification.

---

## 📷 Project Visualizations

The project includes the following visualizations:

### Iris Feature Pairplot

Shows the relationships between the different Iris features and the separation between flower species.

### Logistic Regression Confusion Matrix

Shows the correct and incorrect predictions made by the Logistic Regression model.

### Random Forest Confusion Matrix

Shows the correct and incorrect predictions made by the Random Forest model.

### Model Accuracy Comparison

Compares the accuracy of Logistic Regression and Random Forest.

All visualization files are available in the `images` folder.

---

## 🚀 Getting Started

### Clone or Download the Repository

Download or clone the project repository.

### Navigate to the Project Directory

```bash
cd DataScience-Task1-IrisFlowerClassification
```

### Install Required Libraries

```bash
pip install -r requirements.txt
```

### Launch Jupyter Notebook

```bash
jupyter notebook
```

Open:

```text
Iris_Flower_Classification.ipynb
```

Run the notebook cells sequentially to reproduce the analysis and results.

---

## 📋 Requirements

```text
pandas
numpy
matplotlib
seaborn
scikit-learn
jupyter
```

---

## 📁 Dataset

The Iris dataset contains:

- **150 observations**
- **4 numerical features**
- **3 target classes**

### Classes

- Setosa
- Versicolor
- Virginica

Each class contains 50 observations, making the dataset perfectly balanced.

---

## 💡 Skills Demonstrated

- Data Cleaning
- Data Preprocessing
- Exploratory Data Analysis (EDA)
- Data Visualization
- Machine Learning Classification
- Model Evaluation
- Confusion Matrix Analysis
- Model Comparison
- Feature Selection
- Python Programming
- Pandas Data Manipulation
- Scikit-learn
- Data Interpretation

---

## 🎓 Learning Outcomes

This project helped strengthen understanding of:

- Machine Learning classification workflows
- Exploratory Data Analysis
- Data visualization techniques
- Train-test splitting
- Classification model training
- Model evaluation metrics
- Confusion matrix interpretation
- Feature selection
- Model comparison and selection

---

## 👩‍💻 Author

**Simran Bhasin**

📧 Email: simranbhasin310@gmail.com
💼 LinkedIn: https://www.linkedin.com/in/simranbhasin310 
🐙 GitHub: https://github.com/simranbhasin310
🌐 Portfolio: https://github.com/simranbhasin310/SimranBhasin310.github.io

---

## ⭐ Support

If you found this project useful, consider giving it a ⭐ on GitHub.

---

## 📜 License

This project is created for educational, internship, and portfolio purposes.