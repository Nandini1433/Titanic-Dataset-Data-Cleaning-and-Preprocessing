# Titanic-Dataset-Data-Cleaning-and-Preprocessing
Data Cleaning and Preprocessing of the Titanic dataset using Python. Includes handling missing values, categorical encoding, feature scaling, outlier detection using boxplots, and outlier removal using the IQR method. Tools: Pandas, NumPy, Matplotlib, Seaborn, and Scikit-learn.

# Titanic Dataset – Data Cleaning and Preprocessing

## 📌 Project Overview
This project focuses on cleaning and preprocessing the Titanic dataset using Python. It demonstrates essential data preprocessing techniques used in Data Analytics and Machine Learning.

## 🎯 Objectives
- Understand and explore the dataset.
- Identify and handle missing values.
- Convert categorical data into numerical values.
- Apply feature scaling techniques.
- Visualize and remove outliers.

## 🛠️ Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## 📂 Dataset
The project uses the Titanic dataset containing passenger information such as age, gender, ticket fare, passenger class, and survival status.

## 🔍 Tasks Performed

### 1. Data Loading and Exploration
- Loaded the Titanic dataset.
- Checked dataset shape, columns, and data types.
- Identified missing values and duplicate records.

### 2. Handling Missing Values
- Filled missing Age values using Median.
- Filled missing Embarked values using Mode.
- Removed the Cabin column due to a large number of missing values.

### 3. Categorical Encoding
- Converted Sex into numerical values.
- Applied One-Hot Encoding to the Embarked column.

### 4. Feature Scaling
- Applied StandardScaler.
- Applied MinMaxScaler to numerical features.

### 5. Outlier Detection and Removal
- Visualized outliers using Boxplots.
- Identified outliers using the IQR method.
- Removed outliers from Age and Fare columns.

## 📊 Final Output
The final cleaned dataset is saved as:

`titanic_cleaned.csv`

## 📚 Key Learnings
- Data exploration using Pandas.
- Handling missing values.
- Categorical data encoding.
- Feature scaling and normalization.
- Outlier detection and removal.
- Data visualization.

## 👩‍💻 Author
**Nandini Pandigunta**

GitHub: [Nandini1433](https://github.com/Nandini1433)

---

⭐ This project is part of my learning journey in Python, Data Analytics, and Machine Learning.
