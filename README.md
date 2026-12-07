# Student Performance Indicator

An end-to-end machine learning project that studies how demographic and educational factors relate to student exam scores.

The project dataset contains 1,000 student records with demographic information and math, reading, and writing scores. The accompanying notebooks cover exploratory data analysis and regression model training.

## Table of Contents

- [Problem Statement](#problem-statement)
- [Dataset](#dataset)
- [Key Findings](#key-findings)
- [Model Results](#model-results)
- [Project Structure](#project-structure)
- [Setup](#setup)
- [Running the Project](#running-the-project)
- [Technology Stack](#technology-stack)
- [Project Status](#project-status)

## Problem Statement

Predict or analyze student performance from the following factors:

- Gender
- Race/ethnicity
- Parental level of education
- Lunch type
- Test preparation course

The EDA notebook explores each feature and the relationship between these variables and the three target scores:

- Math score
- Reading score
- Writing score

The model training notebook also prepares an average score target and compares several regression algorithms.

## Dataset

The source CSV is located at [`notebook/data/stud.csv`](notebook/data/stud.csv).

| Column | Description |
|---|---|
| `gender` | Student gender: `male` or `female` |
| `race_ethnicity` | Student group: `group A`, `group B`, `group C`, `group D`, or `group E` |
| `parental_level_of_education` | Parent's highest education level |
| `lunch` | `standard` or `free/reduced` |
| `test_preparation_course` | `none` or `completed` |
| `math_score` | Math exam score |
| `reading_score` | Reading exam score |
| `writing_score` | Writing exam score |

Dataset properties:

- 1,000 rows
- 8 columns
- No missing values
- No duplicate rows
- Dataset source: [Kaggle: Students Performance in Exams](https://www.kaggle.com/datasets/spscientist/students-performance-in-exams)

## Key Findings

Insights from the EDA notebook include:

- Female students have a higher average overall score, while male students score higher on average in math.
- Students receiving a standard lunch generally perform better than students receiving free/reduced lunch.
- Students whose parents have a master's or bachelor's degree have comparatively higher scores.
- Students from groups D and E generally perform better; group A generally performs worse.
- Completing the test preparation course is associated with higher scores in all subjects.
- All three exam scores are strongly related to one another.

These observations describe the supplied dataset and are correlational, not proof of causation.

## Model Results

The model training notebook compares several regressors and reports an average score accuracy/R² of approximately **88.03%**. The test-set R² scores recorded in the notebook are:

| Model | Test R² Score |
|---|---:|
| Ridge Regression | 0.8806 |
| Linear Regression | 0.8803 |
| CatBoost Regressor | 0.8516 |
| AdaBoost Regressor | 0.8498 |
| Random Forest Regressor | 0.8473 |
| Lasso Regression | 0.8253 |
| XGBoost Regressor | 0.8216 |
| K-Neighbors Regressor | 0.7838 |
| Decision Tree Regressor | 0.7603 |

Ridge Regression and Linear Regression are the strongest recorded models. Ridge is the slightly better test-set performer in the current notebook results.

## Project Structure

```text
MLProject/
|-- README.md
|-- requirements.txt
|-- setup.py
|-- notebook/
|   |-- 1 . EDA STUDENT PERFORMANCE .ipynb
|   |-- 2. MODEL TRAINING.ipynb
|   `-- data/stud.csv
|-- src/
|   |-- exception.py
|   |-- logger.py
|   |-- utils.py
|   |-- components/
|   |   |-- data_ingestion.py
|   |   |-- data_transformation.py
|   |   `-- model_trainer.py
|   `-- pipeline/
|       |-- train_pipeline.py
|       `-- predict_pipeline.py
`-- logs/
```

The `src/components` and `src/pipeline` modules are currently scaffolding files and do not yet contain executable implementations.

## Setup

### 1. Clone the repository

```bash
git clone https://github.com/Sathwik2407/MLProject.git
cd MLProject
```

### 2. Create and activate a virtual environment

Windows PowerShell:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

### 3. Install project dependencies

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

The baseline requirements cover pandas, NumPy, and plotting libraries. The model training notebook also imports scikit-learn, XGBoost, and CatBoost, so install them when running that notebook:

```bash
python -m pip install scikit-learn xgboost catboost jupyter
```

## Running the Project

### Explore the data

Open [`notebook/1 . EDA STUDENT PERFORMANCE .ipynb`](notebook/1%20.%20EDA%20STUDENT%20PERFORMANCE%20.ipynb) in Jupyter or VS Code and run the cells from top to bottom.

```bash
jupyter notebook "notebook/1 . EDA STUDENT PERFORMANCE .ipynb"
```

### Train the models

Open [`notebook/2. MODEL TRAINING.ipynb`](notebook/2.%20MODEL%20TRAINING.ipynb) and run the cells from top to bottom.

```bash
jupyter notebook "notebook/2. MODEL TRAINING.ipynb"
```

The training workflow:

1. Load `stud.csv`.
2. Split the data into numerical and categorical features.
3. Apply preprocessing and one-hot encoding.
4. Train and evaluate multiple regression models.
5. Compare test R², RMSE, and MAE metrics.

## Technology Stack

- Python
- pandas
- NumPy
- Matplotlib
- Seaborn
- scikit-learn
- XGBoost
- CatBoost
- Jupyter Notebook

## Project Status

This repository currently provides the EDA and model experimentation notebooks plus basic Python packaging and logging/exception utilities. The components and training/prediction pipelines have not yet been implemented, and no web/API interface is included.