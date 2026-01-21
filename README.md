# PCOS Prediction Using Machine Learning (Hormonal Modality)

This project focuses on predicting **Polycystic Ovary Syndrome (PCOS)** using demographic, clinical, and biochemical (hormonal) data. Multiple machine learning models are developed and evaluated to identify the most reliable predictors and best-performing classification model while ensuring unbiased evaluation.

---

## 🎯 Objectives

* Collect and analyze demographic, clinical, and biochemical features relevant to PCOS.
* Preprocess the dataset and perform feature selection to identify important predictors.
* Develop and evaluate multiple machine learning models:

  * Logistic Regression
  * Decision Tree
  * K-Nearest Neighbors (KNN)
  * Support Vector Machine (SVM)
  * Random Forest
  * Gradient Boosting
  * Multi-layer Perceptron (MLP)
* Identify features that contribute most to PCOS prediction.
* Compare models using **Accuracy, Precision, Recall, and F1-score**.
* Ensure unbiased model evaluation and prevent information leakage using **patient-level data splitting**.

---

## 📊 Dataset Description

The clinical dataset includes:

* **Demographic features:** Age, BMI
* **Clinical features:** Menstrual cycle irregularity, acne, hirsutism
* **Biochemical features:** LH, FSH, AMH and other hormonal parameters

Each patient may have multiple records, which are handled carefully during data splitting.

---

## 🔀 Data Splitting Strategy

To prevent data leakage and ensure fair evaluation:

* Patients were split into **training, validation, and test sets**.
* All records belonging to the same patient were kept within the same group.
* Class stratification was applied to maintain a balanced distribution of **PCOS and Non-PCOS** cases.
* **Class weight adjustments** were applied to address class imbalance during training.

---

## 🤖 Machine Learning Models

Seven machine learning classifiers were trained using the organized clinical dataset:

* Logistic Regression
* Decision Tree
* KNN
* SVM
* Random Forest
* Gradient Boosting
* Multi-layer Perceptron (MLP)

The goal was to assess whether clinical and hormonal health parameters effectively contribute to PCOS prediction.

---

## 📈 Model Performance Evaluation

### 1️⃣ Accuracy, Precision, Recall & F1-Score

* **Gradient Boosting** achieved the best performance:

  * Accuracy: **91.41%**
  * F1-Score: **90.00%**
* **Random Forest** followed closely:

  * Accuracy: **89.57%**
  * F1-Score: **89.00%**
* **Logistic Regression** showed stable and reliable performance:

  * Accuracy: **86.46%**
* **SVM and MLP** demonstrated comparatively weaker performance.

*(Fig. 8.1: Performance comparison of machine learning models for PCOS prediction)*

---

### 2️⃣ Cross-Validation Performance (5-Fold CV)

* A **5-fold cross-validation** strategy was used to prevent overfitting.
* **Gradient Boosting** achieved the highest CV accuracy of **90.54%**, indicating strong stability.
* **Random Forest** showed the smallest gap between test accuracy (**89.57%**) and CV accuracy (**88.54%**), demonstrating robustness and generalization on unseen data.

---

### 3️⃣ Confusion Matrix Analysis

* Confusion matrices were used to evaluate class-wise performance.
* **Gradient Boosting and Random Forest** showed the **lowest false-negative rates**, making them highly suitable for PCOS detection where missing positive cases is critical.
* **SVM and KNN** produced higher false negatives, limiting their effectiveness for this dataset.

---

## 🏆 Key Findings

* Hormonal and clinical parameters significantly contribute to PCOS prediction.
* Gradient Boosting emerged as the **best-performing model** overall.
* Random Forest demonstrated high reliability and robustness.
* Patient-level splitting was crucial in preventing data leakage and ensuring unbiased evaluation.

---

## 🛠️ Tech Stack

* **Programming Language:** Python
* **Libraries:** NumPy, Pandas, Scikit-learn, Matplotlib, Seaborn
* **Tools:** Jupyter Notebook, VS Code

---

## 🔮 Future Scope

* Incorporate imaging or genetic data for multi-modal PCOS prediction.
* Apply explainable AI (SHAP / LIME) for clinical interpretability.
* Deploy the best-performing model as a web-based clinical decision support system.

---


⭐ If you find this project useful, consider giving it a star on GitHub!
