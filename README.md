# Student Performance Prediction Using Machine Learning

## 1. Project Overview
Student Performance Prediction is a Machine Learning project based on Supervised Learning and Regression.
- Predicts students' examination marks using academic and personal factors.
- Analyzes historical student performance data.
- Compares multiple regression algorithms.
- Provides predicted marks through an interactive Streamlit web application.

## 2. Problem Statement
- Student performance depends on several academic and personal factors.
- Traditional evaluation mainly focuses on examination results.
- An automated approach is needed to analyze multiple factors.
- This project estimates examination marks using Machine Learning.

## 3. Project Objectives
- Analyze factors affecting student performance.
- Perform data cleaning and preprocessing.
- Explore relationships between student features and examination marks.
- Implement multiple regression algorithms.
- Compare model performance using evaluation metrics.
- Save the best-performing trained pipeline.
- Develop an interactive prediction application.

## 4. Technologies Used
- **Python:** Main programming language.
- **Pandas:** Dataset loading and manipulation.
- **NumPy:** Numerical operations.
- **Matplotlib:** Data visualization.
- **Seaborn:** Statistical visualization.
- **Scikit-learn:** Preprocessing, model training and evaluation.
- **Streamlit:** Web application development.
- **Joblib:** Saving and loading trained models.
- **Jupyter Notebook:** Model development and experimentation.

## 5. Dataset Description
- Dataset: `StudentPerformanceFactors.csv`
- Each row represents a student record.
- Columns represent academic, personal and environmental factors.
- Target variable: `Exam_Score`.
- Dataset is used for supervised regression.

## Model Comparison

<img width="332" height="245" alt="graph" src="https://github.com/user-attachments/assets/cdc5cf49-b09f-459b-a299-02e6d4b73b07" />


## 6. Input Features
The project uses the following student-related features:
1. Hours Studied
2. Attendance
3. Previous Scores
4. Sleep Hours
5. Tutoring Sessions
6. Physical Activity
7. Parental Involvement
8. Access to Resources
9. Motivation Level
10. Internet Access
11. Family Income
12. Teacher Quality
13. School Type
14. Peer Influence
15. Learning Disabilities
16. Parental Education Level
17. Distance from Home
18. Gender
19. Extracurricular Activities

## 7. Target Variable
- `Exam_Score` is the dependent variable.
- It represents students' examination marks.
- The regression models predict this numerical value.

## 8. Data Preprocessing
The following preprocessing operations are performed:
- Load the CSV dataset using Pandas.
- Inspect dataset structure and data types.
- Identify and remove duplicate records.
- Detect missing values.
- Replace numerical missing values using median imputation.
- Replace categorical missing values using most-frequent imputation.
- Separate numerical and categorical features.
- Prepare data for Machine Learning algorithms.

## 9. Exploratory Data Analysis (EDA)
EDA is performed to understand dataset patterns and relationships.
- Examine dataset dimensions and statistical summaries.
- Analyze study hours against examination marks.
- Analyze attendance against examination marks.
- Generate numerical correlation heatmaps.
- Identify relationships between numerical variables.
- Visualize important patterns using Matplotlib and Seaborn.

## 10. Feature Engineering and Preprocessing
- **SimpleImputer:** Handles missing values.
- **StandardScaler:** Standardizes numerical features.
- **OneHotEncoder:** Converts categorical values into numerical features.
- **ColumnTransformer:** Applies different preprocessing operations to different columns.
- **Pipeline:** Combines preprocessing and model training into one workflow.

## 11. Train-Test Splitting
- Divide the dataset into training and testing sets.
- Training data: 80%.
- Testing data: 20%.
- Use `random_state=42` for reproducibility.
- Training data is used for model fitting.
- Testing data is used for model evaluation.

## 12. Machine Learning Algorithms

### A. Linear Regression
- A supervised regression algorithm.
- Learns linear relationships between input features and examination marks.
- Used as a baseline prediction model.
- Simple and computationally efficient.

### B. Random Forest Regressor
- An ensemble learning algorithm.
- Combines predictions from multiple decision trees.
- Captures nonlinear relationships.
- Suitable for complex student performance patterns.

### C. Gradient Boosting Regressor
- An ensemble learning algorithm.
- Builds decision trees sequentially.
- Each new tree attempts to correct previous prediction errors.
- Can capture complex relationships in the dataset.

## 13. Model Training
- Initialize all three regression algorithms.
- Combine each algorithm with the preprocessing pipeline.
- Train models using `X_train` and `y_train`.
- Store fitted pipelines in `trained_models`.
- Generate predictions using the trained pipelines.

## 14. Model Evaluation
Evaluate the models using the following metrics:

- **MAE:** Measures average absolute prediction error. Lower is better.
- **MSE:** Measures average squared prediction error. Lower is better.
- **RMSE:** Measures the square root of MSE. Lower is better.
- **R² Score:** Measures how well the model explains variation in examination marks. Higher is generally better.

## 15. Model Comparison
- Compare Linear Regression, Random Forest and Gradient Boosting.
- Create a performance comparison table.
- Visualize RMSE, MAE and R² scores.
- Compare actual and predicted examination marks.
- Select the model with the lowest RMSE as the preferred model.

## 16. Model Saving and Loading
- Save the selected trained pipeline using Joblib.
- Store the model as `student_performance_model.pkl`.
- Load the saved model when required.
- Reuse the trained model without repeating training.
- Preserve preprocessing and prediction steps together.

## 17. Streamlit Web Application
The application provides an interactive interface for student performance prediction.

Main functionalities:
- Display the project title and introduction.
- Accept student academic and personal information.
- Provide numerical input fields and categorical dropdowns.
- Validate submitted information.
- Load the saved Machine Learning pipeline.
- Generate predicted examination marks.
- Display student performance categories.
- Show submitted student information.

## 18. Project Structure

```text
student_performance_tracker/
├── app.py
├── predictor.py
├── requirements.txt
├── README.md
├── StudentPerformanceFactors.csv
├── studentmain.ipynb
└── student_performance_model.pkl
```

- `app.py`: Streamlit user interface.
- `predictor.py`: Model loading and prediction functions.
- `requirements.txt`: Required Python libraries.
- `README.md`: Project documentation.
- `StudentPerformanceFactors.csv`: Dataset used for model development.
- `studentmain.ipynb`: Notebook used for model development and experimentation.
- `student_performance_model.pkl`: Trained model loaded by the application.

## 19. Installation and Execution

**Step 1: Install dependencies**

```bash
pip install -r requirements.txt
```

**Step 2: Run the application**

```bash
streamlit run app.py
```

**Step 3: Open in browser**

```text
http://localhost:8501
```

## 20. Expected Output
The system provides:
- Predicted examination marks.
- Student performance category.
- Submitted student information.
- Model performance comparison.
- Actual versus predicted score visualization.

## 21. Advantages
- Automates examination score estimation.
- Analyzes multiple student-related factors.
- Compares different regression algorithms.
- Provides consistent data preprocessing.
- Supports reusable trained models.
- Can be integrated with a web application.
- Demonstrates practical Machine Learning applications.

## 22. Limitations
- Prediction depends on dataset quality.
- Predictions may differ from actual examination results.
- External factors may not be included in the dataset.
- Model performance depends on training data.
- Predictions should not replace teacher judgment.
- Dataset bias may affect prediction fairness.

## 23. Future Scope
- Apply hyperparameter tuning.
- Implement cross-validation.
- Add more regression algorithms.
- Improve the Streamlit dashboard.
- Integrate a student database.
- Add prediction history.
- Implement feature importance and explainable AI.
- Deploy the application on a cloud platform.
- Monitor model performance using new data.

## 24. Conclusion
Student Performance Prediction demonstrates the application of Supervised Machine Learning and Regression in education.

The project analyzes student-related factors, performs data preprocessing, trains three regression algorithms and compares their performance using standard evaluation metrics.

The selected model is saved using Joblib for future predictions.

The Streamlit application provides an interactive way to estimate student examination marks.

Overall, the project demonstrates how Machine Learning can support educational data analysis and academic performance estimation.

## 25. References
- Python: https://docs.python.org/
- Pandas: https://pandas.pydata.org/docs/
- NumPy: https://numpy.org/doc/
- Matplotlib: https://matplotlib.org/
- Seaborn: https://seaborn.pydata.org/
- Scikit-learn: https://scikit-learn.org/stable/
- Streamlit: https://docs.streamlit.io/
- Joblib: https://joblib.readthedocs.io/