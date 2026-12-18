# Iris Species Classifier (KNN)

![Python](https://img.shields.io/badge/Python-3.11-blue)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-KNN-orange)
![Streamlit](https://img.shields.io/badge/Streamlit-Web%20App-red)
![Docker](https://img.shields.io/badge/Docker-Containerized-blue)
![Test Accuracy](https://img.shields.io/badge/Test%20Accuracy-100%25-green)
![Cross Validation](https://img.shields.io/badge/CV%20Accuracy-96.67%25-green)
![Project](https://img.shields.io/badge/Project-01%2F20-blue)

## 20 AI Projects Challenge — Project 01/20

This project is part of my 20 AI Projects Challenge,
which consists of 10 Machine Learning projects and
10 Deep Learning projects.

## Project Overview

An interactive Machine Learning application for
classifying Iris flowers into three different species
using the K-Nearest Neighbors (KNN) algorithm.

The application allows users to adjust flower
measurements, customize the number of nearest
neighbors, and visualize classification probabilities
in real time through a Streamlit interface.

The project also includes a separate model evaluation
pipeline and a containerized execution environment
using Docker.

## Project Objectives

- Apply supervised Machine Learning concepts.
- Understand the K-Nearest Neighbors algorithm.
- Perform multiclass classification.
- Develop an understanding of model evaluation.
- Analyze classification performance metrics.
- Visualize classification probabilities.
- Containerize Machine Learning applications.
- Ensure reproducible model evaluation.

## Dataset

The project uses the Iris dataset provided by
Scikit-learn.

### Dataset Characteristics

| Characteristic | Value |
|---|---|
| Total Samples | 150 |
| Input Features | 4 |
| Target Classes | 3 |
| Samples per Class | 50 |
| Task Type | Multiclass Classification |

### Input Features

| Feature | Unit |
|---|---|
| Sepal Length | cm |
| Sepal Width | cm |
| Petal Length | cm |
| Petal Width | cm |

### Target Classes

- Iris Setosa
- Iris Versicolor
- Iris Virginica

## Machine Learning Algorithm

### K-Nearest Neighbors (KNN)

KNN is a supervised Machine Learning algorithm
that classifies new samples based on the majority
class among their nearest neighbors.

The algorithm identifies neighboring samples using
a distance metric and determines the predicted
class through majority voting.

### Model Configuration

| Parameter | Value |
|---|---|
| Algorithm | K-Nearest Neighbors |
| Default K | 5 |
| Available K Range | 1–15 |
| Distance Metric | Euclidean Distance |
| Weights | Uniform |
| Learning Type | Supervised Learning |
| Classification Type | Multiclass |

The application allows users to dynamically adjust
the K hyperparameter and observe its effect on
classification predictions.

## Key Features

- Interactive Streamlit web interface.
- Real-time flower species classification.
- Adjustable K hyperparameter.
- Four customizable numerical input features.
- Classification probability visualization.
- Independent model evaluation script.
- Stratified train-test split.
- Stratified 5-fold cross-validation.
- Classification report and confusion matrix.
- Docker-based execution environment.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Scikit-learn | Machine Learning and evaluation |
| Pandas | Data manipulation |
| NumPy | Numerical computing |
| Streamlit | Interactive web application |
| Matplotlib | Visualization dependency |
| Docker | Application containerization |
| Git | Version control |
| GitHub | Source code hosting |

## Application Workflow

1. Load the Iris dataset.
2. Select the number of nearest neighbors.
3. Fit the KNN classification model.
4. Enter flower measurements.
5. Generate classification probabilities.
6. Display the predicted flower species.
7. Visualize the prediction results.

## Model Evaluation

A separate evaluation script was implemented to
assess the performance of the KNN classifier using
unseen test samples and cross-validation.

The evaluation uses the same default model
configuration as the interactive application (K=5).

### Evaluation Configuration

| Parameter | Value |
|---|---|
| Training Data | 80% |
| Testing Data | 20% |
| Training Samples | 120 |
| Testing Samples | 30 |
| Random State | 42 |
| Stratified Split | Enabled |
| Cross-Validation | Stratified 5-Fold |
| Number of Neighbors | 5 |
| Feature Scaling | Not Applied |

### Performance Summary

| Metric | Result |
|---|---:|
| Test Accuracy | 100.00% |
| Macro Precision | 1.00 |
| Macro Recall | 1.00 |
| Macro F1-Score | 1.00 |
| Correct Predictions | 30/30 |
| Incorrect Predictions | 0/30 |
| Mean Cross-Validation Accuracy | 96.67% |
| Cross-Validation Standard Deviation | 2.98 percentage points |

### Classification Report

| Class | Precision | Recall | F1-Score | Support |
|---|---:|---:|---:|---:|
| Setosa | 1.00 | 1.00 | 1.00 | 10 |
| Versicolor | 1.00 | 1.00 | 1.00 | 10 |
| Virginica | 1.00 | 1.00 | 1.00 | 10 |
| Macro Average | 1.00 | 1.00 | 1.00 | 30 |
| Weighted Average | 1.00 | 1.00 | 1.00 | 30 |

### Confusion Matrix

| Actual / Predicted | Setosa | Versicolor | Virginica |
|---|---:|---:|---:|
| Setosa | 10 | 0 | 0 |
| Versicolor | 0 | 10 | 0 |
| Virginica | 0 | 0 | 10 |

The classifier correctly classified all 30 samples
in the selected test set, with no misclassifications.

### Cross-Validation Results

| Fold | Accuracy |
|---|---:|
| Fold 1 | 100.00% |
| Fold 2 | 96.67% |
| Fold 3 | 93.33% |
| Fold 4 | 100.00% |
| Fold 5 | 93.33% |
| **Mean Accuracy** | **96.67%** |
| **Standard Deviation** | **2.98 percentage points** |

### Results Interpretation

The KNN classifier achieved 100% accuracy on the
selected 20% test set.

The stratified 5-fold cross-validation achieved
a mean accuracy of 96.67%, demonstrating strong
classification performance across different
partitions of the dataset.

However, the perfect test accuracy should not be
interpreted as guaranteed performance on all
unseen data.

The cross-validation results provide a broader
estimate of the model's generalization performance.

The evaluation was conducted separately from the
interactive application, which fits its model
using the complete Iris dataset.

## Project Structure

```text
1-iris-classifier/
|
|-- screenshots/
|   |-- setosa-prediction.png
|   |-- versicolor-prediction.png
|   |-- virginica-prediction.png
|
|-- app.py
|-- evaluate_model.py
|-- requirements.txt
|-- Dockerfile
|-- .dockerignore
|-- .gitignore
|-- README.md
```

### File Descriptions

| File | Description |
|---|---|
| app.py | Streamlit application and KNN classification |
| evaluate_model.py | Model evaluation and performance metrics |
| requirements.txt | Python dependencies |
| Dockerfile | Docker image configuration |
| .dockerignore | Docker build exclusions |
| .gitignore | Git tracking exclusions |
| screenshots/ | Application prediction screenshots |
| README.md | Project documentation |

## Run with Docker

### Prerequisites

- Docker installed and running.
- Git installed if cloning the repository.

### Step 1: Build the Docker Image

```bash
docker build -t iris-classifier:1.0 .
```

### Step 2: Run the Docker Container

```bash
docker run -d -p 127.0.0.1:8501:8501 --name iris-app iris-classifier:1.0
```

### Step 3: Access the Application

Open the following URL in your browser:

http://localhost:8501

### Step 4: Stop the Container

```bash
docker stop iris-app
```

### Step 5: Restart the Container

```bash
docker start iris-app
```

## Run Model Evaluation with Docker

The evaluation script can be executed using the
existing Docker image without rebuilding it.

Run the following command from the project directory
using Windows PowerShell:

```powershell
docker run --rm -v "${PWD}/evaluate_model.py:/app/evaluate_model.py:ro" iris-classifier:1.0 python /app/evaluate_model.py
```

The command creates a temporary Docker container
and mounts the evaluation script in read-only mode.

The container is automatically removed after
the evaluation is completed.

The evaluation generates:

- Test Accuracy.
- Classification Report.
- Precision, Recall, and F1-Score.
- Confusion Matrix.
- Individual Cross-Validation Scores.
- Mean Cross-Validation Accuracy.
- Standard Deviation.

## Run Locally Without Docker

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Run the Streamlit application:

```bash
streamlit run app.py
```

Run the model evaluation:

```bash
python evaluate_model.py
```

## Application Screenshots

### Iris Setosa Prediction

![Setosa Prediction](screenshots/setosa-prediction.png)

### Iris Versicolor Prediction

![Versicolor Prediction](screenshots/versicolor-prediction.png)

### Iris Virginica Prediction

![Virginica Prediction](screenshots/virginica-prediction.png)

## Functional Testing

The interactive application was successfully tested
using different flower measurements to demonstrate
all three classification outputs.

| Test Case | Predicted Class | Status |
|---|---|---|
| Test 01 | Setosa | Passed |
| Test 02 | Versicolor | Passed |
| Test 03 | Virginica | Passed |

These functional tests demonstrate the application
behavior and are separate from the statistical
model evaluation.

## Learning Outcomes

Through this project, I gained practical experience in:

- Supervised Machine Learning.
- Multiclass classification.
- KNN algorithm and hyperparameters.
- Classification probability interpretation.
- Train-test splitting.
- Stratified sampling.
- Cross-validation.
- Model performance evaluation.
- Classification metrics.
- Confusion matrix interpretation.
- Interactive Machine Learning applications.
- Docker images and containers.
- Docker port mapping.
- Docker bind mounts.
- Reproducible execution environments.
- Technical project documentation.

## Future Improvements

- Apply feature scaling using StandardScaler.
- Implement Scikit-learn pipelines.
- Optimize K using GridSearchCV.
- Compare different distance metrics.
- Compare KNN with other classification algorithms.
- Visualize the confusion matrix using a heatmap.
- Add interactive model performance dashboards.
- Deploy the application to a cloud platform.

## Acknowledgments

The original application is based on educational
materials provided during my AI training course.

As part of my personal 20 AI Projects Challenge,
I extended the project with a separate model
evaluation script, Docker-based execution and
testing, performance analysis, and comprehensive
technical documentation.

## Author

**Hossam Abd Elgwad**

Mathematics & Computer Science Graduate

Areas of Interest:

- Artificial Intelligence
- Machine Learning
- Deep Learning
- Data Analysis
- Software Engineering

---

**20 AI Projects Challenge | Project 01/20**