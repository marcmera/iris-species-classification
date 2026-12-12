
# Iris Species Classification

A Machine Learning project focused on exploring and classifying Iris flower species using Python and Scikit-learn.

The objective is to analyze the Iris dataset, visualize relationships between flower measurements, train different classification algorithms and compare their performance in predicting Iris flower species.

## Project Overview

The Iris dataset is a well-known dataset in Machine Learning and Statistics. It contains measurements of three Iris flower species:

- Setosa
- Versicolor
- Virginica

Each sample includes four numerical features:

- Sepal Length
- Sepal Width
- Petal Length
- Petal Width

The dataset contains 150 samples, with 50 observations per species.

## Technologies Used

- **Python** – Programming language.
- **NumPy** – Numerical computing and data manipulation.
- **Matplotlib** – Data visualization.
- **Scikit-learn** – Dataset loading, classification algorithms and model evaluation.
- **Jupyter Notebook** – Interactive development and analysis.

## Project Structure

```text
iris-species-classification/
│
├── data/
│   └── Iris.csv
│
├── notebooks/
│   └── iris_classification.ipynb
│
├── README.md
├── requirements.txt
├── .gitignore
└── LICENSE
```

## Project Workflow

### 1. Data Loading and Visualization

- Load the Iris dataset from a CSV file.
- Extract the four numerical features and species labels.
- Create scatter plots to explore relationships between flower measurements.
- Visualize all six combinations of numerical features.

### 2. Data Preparation

- Load the Iris dataset using Scikit-learn.
- Separate independent variables (features) and the target variable (species).
- Split the dataset into training (70%) and testing (30%) sets.

### 3. Model Training

Implement six different Machine Learning classification algorithms:

- Logistic Regression
- Decision Tree
- Random Forest
- Support Vector Machine (SVM)
- Gaussian Process Classifier
- AdaBoost

### 4. Model Evaluation

Evaluate and compare the models using:

- **Confusion Matrices** – Visualize correct and incorrect predictions for each Iris species.
- **Classification Reports** – Examine precision, recall, F1-score and support for each class.
- **Accuracy Comparison** – Compare the overall classification accuracy of all six models.
- **Performance Comparison Table** – Summarize the evaluation metrics to identify the best-performing algorithms.

## Model Performance

The following table summarizes the results obtained on the test set (45 samples):

| Model                  |        Accuracy |     Precision |        Recall |      F1-score |
| ---------------------- | --------------: | ------------: | ------------: | ------------: |
| Logistic Regression    |           93.3% |           94% |           93% |           93% |
| Decision Tree          |           91.1% |           92% |           91% |           91% |
| Random Forest          |           93.3% |           94% |           93% |           93% |
| Support Vector Machine | **95.6%** | **96%** | **96%** | **96%** |
| Gaussian Process       | **95.6%** | **96%** | **96%** | **96%** |
| AdaBoost               |           91.1% |           92% |           91% |           91% |

*Precision, recall and F1-score correspond to the weighted averages from the classification reports.*

### Results and Conclusions

Support Vector Machine and Gaussian Process achieved the highest accuracy, both reaching 95.6%.

All six models correctly classified every Setosa sample. Most classification errors occurred between Versicolor and Virginica, which were more difficult to distinguish.

Overall, SVM and Gaussian Process provided the best results in this experiment.

## Installation

Clone the repository:

```bash
git clone https://github.com/marcmera/iris-species-classification.git
cd iris-species-classification
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate the environment:

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

## Dataset

The project uses the Iris flower dataset.

A CSV version is used for the initial data loading and visualization exercises. The classification models use the Iris dataset provided by Scikit-learn.

The original CSV dataset is available on [Kaggle](https://www.kaggle.com/datasets/arshid/iris-flower-dataset).

## Running the Project

Open the notebook:

```text
notebooks/iris_classification.ipynb
```

Run it using Jupyter Notebook or Visual Studio Code with the appropriate Python environment and Jupyter kernel selected.

## Future Improvements

- Use stratified train-test splitting.
- Improve data preprocessing and feature scaling.
- Experiment with hyperparameter tuning.
- Visualize decision boundaries.
- Compare model performance using cross-validation.

## Author

**Marc Mera**

A Machine Learning project focused on exploring data analysis, preprocessing and classification algorithms using Python and Scikit-learn.
