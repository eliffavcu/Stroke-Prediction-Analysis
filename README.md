# Stroke Prediction using K-Nearest Neighbors (KNN)

This project aims to predict the likelihood of a stroke based on various clinical and demographic features using the **K-Nearest Neighbors (KNN)** classification algorithm.

## 🚀 Project Overview

The analysis follows a machine learning pipeline to identify high-risk patients:
1. **Data Preparation:** Loading and exploring the medical dataset.
2. **Data Cleaning:** Handling missing values and removing irrelevant features (e.g., patient IDs).
3. **Exploratory Data Analysis (EDA):** Visualizing distributions and relationships between features like age, hypertension, and glucose levels.
4. **Feature Engineering:** Scaling numerical data and encoding categorical variables.
5. **Model Building:** Implementing and tuning a KNN classifier.
6. **Evaluation:** Assessing performance using Accuracy and Confusion Matrices.

## 📊 Dataset

The project uses the `healthcare-dataset-stroke-data.csv`, which includes:
- **Target:** `stroke` (1 if the patient had a stroke, 0 otherwise)
- **Clinical Features:** Hypertension, heart disease, average glucose level, BMI.
- **Demographic Features:** Gender, age, marital status, work type, residence type.

## 🛠️ Requirements

To run this project, you need **Python 3.x** and the following libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

## 📂 Project Structure

- `stroke_prediction_analysis.ipynb`: The main notebook containing the analysis and model implementation.
- `healthcare-dataset-stroke-data.csv`: The dataset used for the project.
- `.gitignore`: Standard Python and Jupyter ignore patterns.
- `.gitattributes`: Configuration for GitHub language detection.

---
*Project by Elif Avcu*
