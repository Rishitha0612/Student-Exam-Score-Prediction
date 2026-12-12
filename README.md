# Student-Exam-Score-Prediction
# Student Exam Score Prediction using Random Forest

## About the Project

This project uses Machine Learning to predict students' examination scores based on different academic and lifestyle factors.

A **Random Forest Regressor** is used to train the model and predict exam scores using the available student dataset.

The project was developed using Python and Google Colab.

## Objectives

- Understand the basics of Machine Learning.
- Explore and analyze student performance data.
- Identify factors that may influence examination scores.
- Build a predictive model using Random Forest Regression.
- Predict student exam scores based on input features.

## Dataset Description

The dataset contains the following attributes:

| Feature | Description |
|---|---|
| StudentID | Unique student identifier |
| StudentName | Student name |
| StudyHours | Hours spent studying |
| AttendancePercentage | Student attendance percentage |
| PreviousScores | Previous examination scores |
| SleepHours | Average hours of sleep |
| ExamScore | Final examination score (target variable) |

**Target Variable:** ExamScore

**Input Features:** StudyHours, AttendancePercentage, PreviousScores, SleepHours.

StudentID and StudentName are not used as predictive features.

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn (if used)
- Scikit-learn

## Machine Learning Algorithm

### Random Forest Regression

Random Forest is an ensemble Machine Learning algorithm that combines multiple decision trees to produce a prediction.

For regression problems, it combines the predictions of multiple trees, generally by averaging them.

It is used in this project to predict students' examination scores.

## Project Workflow

1. Import the required Python libraries.
2. Load the student dataset.
3. Perform data exploration and preprocessing.
4. Separate input features and target variable.
5. Split the dataset into training and testing sets.
6. Train the Random Forest Regression model.
7. Predict examination scores.
8. Evaluate the model's performance.

## Model Evaluation

The model can be evaluated using the following regression metrics:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R-squared (R²)

**Actual model results:** To be updated after running the evaluation code.

## How to Run the Project

1. Clone this repository:

   ```bash
   git clone https://github.com/YOUR-USERNAME/Student-Exam-Score-Prediction.git
   ```

2. Navigate to the project directory:

   ```bash
   cd Student-Exam-Score-Prediction
   ```

3. Install the required libraries:

   ```bash
   pip install -r requirements.txt
   ```

4. Open the `.ipynb` notebook in Google Colab or Jupyter Notebook.

5. Run the cells to train the model and generate predictions.

## Learning Outcomes

Through this project, I gained practical experience in:

- Understanding supervised Machine Learning.
- Working with structured datasets using Pandas.
- Feature selection and target variable identification.
- Training a Random Forest Regression model.
- Understanding model evaluation metrics.
- Making predictions using a trained ML model.

## Future Improvements

- Experiment with other regression algorithms.
- Perform hyperparameter tuning.
- Improve model accuracy through feature engineering.
- Develop a simple web application for predicting exam scores.

**Author:** Rishitha Vemishetti

**Project Type:** Beginner Machine Learning Project

**Algorithm:** Random Forest Regression
