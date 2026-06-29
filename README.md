# Australian Rain Prediction using Machine Learning

## Project Overview

This project predicts whether it will rain the next day in Australia using machine learning classification algorithms. The model learns from historical weather data containing features like temperature, humidity, rainfall, wind speed, pressure, cloud cover, and sunshine.

The objective is to compare different classification models and build an optimized model for predicting the **RainTomorrow** target variable.

---

## Dataset

- Source: Kaggle – Australia Weather Dataset
- Rows: 145,460
- Features: 22 weather-related features
- Target: RainTomorrow (Yes/No)

---

## Project Workflow

### Data Analysis (EDA)
Performed exploratory data analysis including:

- Missing value analysis
- Target distribution analysis
- Weather feature analysis
- Correlation analysis
- Feature importance analysis

### Data Preprocessing

- Handled missing values
- Encoded categorical features
- Split data into training and validation sets
- Applied feature scaling where required

### Model Building

Trained and compared multiple classification models:

- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier
- XGBoost Classifier

### Hyperparameter Tuning

Optimized models using hyperparameter tuning to improve validation performance and reduce overfitting.

---

## Model Evaluation

Models were evaluated using:

- Accuracy Score
- Precision Score
- Confusion Matrix

The best-performing model was selected based on validation performance.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Plotly
- Scikit-learn
- XGBoost
- Jupyter Notebook

---


---

## Results

- Built multiple machine learning classification models for rainfall prediction.
- Compared model performance and selected the best model.
- Applied tuning techniques to improve model generalization.

---

## Future Improvements

- Advanced feature engineering
- Handle class imbalance
- Build an interactive weather prediction application

---

## Visualizations

Includes:

- Target Distribution
  
  <img width="1363" height="444" alt="image" src="https://github.com/user-attachments/assets/902a0666-93bb-4bf6-b0b2-253b8e8aa984" />
---

- Weather Feature Analysis
  
  <img width="1277" height="466" alt="image" src="https://github.com/user-attachments/assets/bcc87c14-da7b-484d-85ce-a914e24caa49" />
---

- Feature Importance
  
  <img width="809" height="524" alt="image" src="https://github.com/user-attachments/assets/f408e0f3-6541-49cb-aadd-79b4a929f912" />
---

- Confusion Matrix
  
<img width="631" height="485" alt="image" src="https://github.com/user-attachments/assets/10c1a831-fd6f-4cc9-a9d3-4e51a244e210" />

---

## Author

**Ashwini Prajapati**

Aspiring Machine Learning Engineer focused on Data Science and building end-to-end ML projects.
