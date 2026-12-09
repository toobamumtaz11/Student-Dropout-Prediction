# Student Dropout Prediction

## About the Project
This project uses Machine Learning to predict whether a student is likely to drop out of university or not.

The goal is to understand student data and identify students who may need extra support during their studies.

## Dataset
I used the **Predict Students' Dropout and Academic Success** dataset from the UCI Machine Learning Repository.

- Number of records: 4,424 students
- The dataset contains student and academic information.
- The target column is `Target`.

## Tools and Libraries
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Google Colab / VS Code

## Project Steps
1. Load the dataset.
2. Explore the data.
3. Check for missing and duplicate values.
4. Prepare and clean the data.
5. Select the features and target.
6. Train Machine Learning models.
7. Compare model performance.
8. Visualize the results.

## Machine Learning Models
I used two Machine Learning models:

- Logistic Regression
- Decision Tree Classifier

The models are compared to see how well they predict student dropout.

## Target
The original dataset has three categories:

- Dropout
- Enrolled
- Graduate

For this project, I converted the target into two categories:

- **1:** Dropout
- **0:** Not Dropout (Enrolled or Graduate)

The prediction uses information available up to the end of the first semester. Second-semester information is excluded.

## Project Structure
```text
Student-Dropout-Prediction/
│
├── data.csv
├── Student_Dropout_Prediction.ipynb
├── README.md
└── requirements.txt
```

## How to Run
1. Download or clone this project.
2. Open the project folder in VS Code.
3. Install the required libraries:
   `pip install -r requirements.txt`
4. Open the Jupyter Notebook.
5. Run the notebook cells one by one.

## Dataset Source
UCI Machine Learning Repository:

https://archive.ics.uci.edu/dataset/697/predict+students+dropout+and+academic+success

## Note
This project is for learning and educational purposes. Its predictions are not guaranteed to be correct and should not be the only basis for decisions about students.