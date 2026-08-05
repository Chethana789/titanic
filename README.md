# titanic


Here is a professional **README.md** for your **Titanic Survival Prediction** project.

# Titanic Survival Prediction using Machine Learning

## Project Overview

This project predicts whether a passenger on the Titanic would survive based on passenger details such as age, gender, passenger class, fare, family members, and embarkation port. The project uses the **Random Forest Classifier** from Scikit-learn and includes data preprocessing, exploratory data analysis (EDA), model training, evaluation, and prediction for a new passenger.

---

## Objectives

* Perform data preprocessing and cleaning.
* Analyze the Titanic dataset using visualizations.
* Build a machine learning model to predict passenger survival.
* Evaluate the model using accuracy, confusion matrix, and classification report.
* Predict survival for new passenger data.

---

## Dataset

The dataset used is the **Titanic Train Dataset** from Kaggle.

**Dataset Features**

* PassengerId
* Survived (Target Variable)
* Pclass
* Name
* Sex
* Age
* SibSp
* Parch
* Ticket
* Fare
* Cabin
* Embarked

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

---

## Machine Learning Algorithm

**Random Forest Classifier**

Random Forest is an ensemble learning algorithm that combines multiple decision trees to improve prediction accuracy and reduce overfitting.

---

## Data Preprocessing

The following preprocessing steps were performed:

* Filled missing values in the **Age** column using the median.
* Filled missing values in the **Embarked** column using the mode.
* Removed the **Cabin** column because it contained many missing values.
* Converted categorical features (**Sex** and **Embarked**) into numerical values using Label Encoding.

---

## Exploratory Data Analysis (EDA)

The project includes the following visualizations:

1. Survival Count
2. Gender Distribution
3. Survival by Gender
4. Passenger Class vs Survival
5. Age Distribution
6. Fare Distribution
7. Age Boxplot
8. Age vs Passenger Class
9. Embarked vs Survival
10. Correlation Heatmap
11. Confusion Matrix
12. Feature Importance Graph

---

## Model Training

* Train-Test Split: **80% Training**, **20% Testing**
* Algorithm: **Random Forest Classifier**
* Number of Trees: **100**
* Random State: **42**

---

## Model Evaluation

The model performance is evaluated using:

* Accuracy Score
* Confusion Matrix
* Classification Report

  * Precision
  * Recall
  * F1-Score

---

## Feature Importance

The project displays the importance of each feature used by the Random Forest model, helping identify which factors most influence survival prediction.

---

## New Passenger Prediction

The trained model can predict whether a new passenger is likely to survive by entering values for:

* Passenger Class
* Gender
* Age
* Fare
* Number of Siblings/Spouses
* Number of Parents/Children
* Embarkation Port

---

## Project Structure

```
Titanic-Survival-Prediction/
│
├── train.csv
├── Titanic_Survival_Prediction.ipynb
├── README.md
└── requirements.txt
```

---

## Installation

Install the required Python libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

---

## How to Run

1. Download the Titanic dataset (`train.csv`) from Kaggle.
2. Place the dataset in the project directory.
3. Run the Python script or Jupyter Notebook.
4. View the generated visualizations and evaluation metrics.
5. Modify the `new_passenger` data to test custom predictions.

---

## Future Improvements

* Hyperparameter tuning using GridSearchCV or RandomizedSearchCV.
* Compare multiple machine learning algorithms.
* Perform advanced feature engineering.
* Deploy the model using Flask or Streamlit.
* Build a web interface for real-time predictions.

---

## Conclusion

This project demonstrates a complete machine learning workflow, including data preprocessing, exploratory data analysis, model training, evaluation, feature importance analysis, and prediction. It serves as an excellent beginner-friendly example of a supervised classification problem using Python and Scikit-learn.

You can also add screenshots of the graphs and the model output to your GitHub repository to make the README more attractive and informative.
