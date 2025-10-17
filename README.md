# 📚 Student Exam Performance: Decision Tree Classification

## Project Overview

This project focuses on predicting **student exam performance** (specifically, classifying whether a student will **Pass** or **Fail** an exam) based on various demographic, social, and academic factors. The input features include gender, parental education, lunch type, test preparation course completion, and individual subject scores (Math, Reading, Writing).

We utilize the **Decision Tree Classifier** for this task. Decision Trees are excellent for educational data because the resulting model structure can be visualized as a clear set of hierarchical rules, which can provide actionable insights for educators and administrators.

## Key Files

| File Name | Description |
| :--- | :--- |
| `Student_exam_performance(DT).ipynb` | The main Jupyter Notebook containing the data cleaning, feature encoding, Decision Tree model training, and performance evaluation. |
| `data.csv` | The dataset containing 1000 student records with demographic information and exam scores. |
| `README.md` | This overview file. |

## Methodology

### 1. Data Preparation and Feature Engineering
A crucial step for this project was transforming the raw scores into a binary target variable ('Pass'/'Fail') and preparing the features:

* **Target Variable Creation:** A composite score (e.g., average of all three subjects) was calculated, and a threshold was applied to create the binary **Target Variable** (`Pass`/`Fail`).
* **Feature Encoding:** Categorical features (like `gender`, `parental level of education`, etc.) were converted into numerical values using techniques like **One-Hot Encoding** to be used by the Decision Tree.

### 2. Decision Tree Classifier
The Decision Tree model was trained to map the input student features to the predicted outcome (`Pass` or `Fail`).

* **Model Training:** The model recursively splits the data based on the features that provide the most information gain, creating the most homogeneous groups possible (i.e., groups that are mostly 'Pass' or mostly 'Fail').
* **Model Visualization:** The intrinsic structure of the Decision Tree allows for easy visualization of the exact rules used for classification.

## Model Performance Analysis

The Decision Tree model demonstrated outstanding predictive capability on the student performance data:

| Metric | Result | Interpretation |
| :--- | :--- | :--- |
| **Accuracy (Overall)** | $\mathbf{0.955}$ | The model correctly predicted the Pass/Fail status for $\mathbf{95.5\%}$ of the students in the test set. |

### Key Insights from the Decision Tree

The high accuracy suggests that the model effectively identified the primary drivers of student performance. While class-specific metrics are missing, the overall success points to strong predictive power across both classes.

1.  **Most Important Features:** The decision tree's root and initial splits typically highlight the most impactful features. For this dataset, **Test Preparation Course completion** and the individual **Math Score** or **Reading Score** are often the top predictors.
2.  **Actionable Insights:** The rules learned by the Decision Tree can be directly used by educators. For example, a key rule might be: "If a student has a Math Score below 50 **AND** did not complete the test preparation course, the prediction is Fail." Such rules pinpoint high-risk students or critical intervention areas.

## Technologies and Libraries

* **Python 3.x**
* **VS code**
* `pandas` (for data manipulation)
* `scikit-learn` (for **DecisionTreeClassifier**, preprocessing, and metrics)
* `matplotlib` & `seaborn` (for visualization, including the Confusion Matrix)

You can also view the notebook directly on GitHub or platforms like **Google Colab** without needing a local setup.

## 👩‍💻 Author
**Aditi K**  
CSE (AI & ML) | Student Exam Performance | DT
