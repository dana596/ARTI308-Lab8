# KNN Lab 

## 📌 Overview

This project applies the **K-Nearest Neighbors (KNN)** algorithm on two datasets:

* Classified Data
* KNN_Project_Data

The goal is to build a classification model, evaluate its performance, and choose the optimal value of K.

---

## 📊 Steps

### 1. Import Libraries

Used libraries:

* pandas
* numpy
* seaborn
* matplotlib
* scikit-learn

---

### 2. Load Dataset

Datasets are loaded using `pandas.read_csv()`.

---

### 3. Data Preprocessing

* Applied **StandardScaler** to normalize features.
* Removed target column before scaling.

---

### 4. Train-Test Split

* Data split into:

  * 70% training
  * 30% testing

---

### 5. Model Training

* Used `KNeighborsClassifier`
* Initial K value = 1

---

### 6. Evaluation

* Confusion Matrix
* Classification Report

---

### 7. Choosing Best K

* Tested K values from 1 to 40
* Calculated error rate
* Selected optimal K based on lowest error

---

### 8. Visualization

* Plotted **Error Rate vs K Value**

---

## 📈 Results

* Model performance improved after selecting optimal K
* Accuracy depends on chosen K value

---

## 🛠️ Tools Used

* Python
* Google Colab
* Scikit-learn

---

## 📎 Notes

* Feature scaling is essential for KNN
* Choosing the right K significantly affects performance
