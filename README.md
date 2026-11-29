
# Implement CI/CD Pipeline Using GitHub Actions

## Assignment 7 - MLOps

## Overview

This project implements a basic Continuous Integration and Continuous Deployment (CI/CD) pipeline for a Machine Learning application using GitHub Actions.

The application uses the Iris dataset from Scikit-learn and trains a Logistic Regression model. Automated unit testing is performed using Pytest. GitHub Actions automates the testing process whenever code is pushed to the main branch or a Pull Request is created.

Deployment is simulated and only executes when the test job succeeds and the workflow is running on the main branch.

## Objectives

- Understand CI/CD in MLOps.
- Create and manage a GitHub repository.
- Configure GitHub Actions workflows.
- Automate Python code testing.
- Implement a basic continuous deployment workflow.
- Demonstrate how automated testing prevents deployment of failing code.

## Project Structure

```text
Assignment7-CICD/
├── .github/
│   └── workflows/
│       └── ci-cd.yml
├── src/
│   └── model.py
├── tests/
│   └── test_model.py
├── requirements.txt
├── app.py
└── README.md
```

## Technologies Used

- Python 3.11
- Scikit-learn
- Pytest
- Git
- GitHub
- GitHub Actions

## Machine Learning Application

The application uses the Iris dataset and Logistic Regression for classification.

The model implementation performs the following steps:

1. Loads the Iris dataset.
2. Splits the dataset into training and testing data.
3. Trains a Logistic Regression model.
4. Generates predictions.
5. Calculates model accuracy.

## Running the Application Locally

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the application:

```bash
python app.py
```

## Running Unit Tests

Execute the tests using:

```bash
pytest -v
```

The test validates that the model achieves an accuracy of at least 80%.

## CI/CD Pipeline

The GitHub Actions workflow is configured in:

`.github/workflows/ci-cd.yml`

The pipeline is triggered on:

- Push to the main branch.
- Pull Requests targeting the main branch.

### Continuous Integration (CI)

The CI job performs the following operations:

1. Checks out the repository.
2. Sets up Python 3.11.
3. Installs the project dependencies.
4. Executes unit tests using Pytest.

### Continuous Deployment (CD)

The deployment job:

1. Runs only after the test job succeeds.
2. Executes only on pushes to the main branch.
3. Simulates deployment through shell commands.

Deployment is simulated using:

```bash
echo "Deployment started..."
echo "ML application deployed successfully."
```

## Pipeline Workflow

```text
Developer
   |
   v
GitHub Repository
   |
   v
GitHub Actions
   |
   v
Test ML Application
   |
   v
Tests Passed?
   |
   +---- No ----> Pipeline Failed / Deployment Skipped
   |
   +---- Yes ---> Deploy Application
                     |
                     v
               Deployment Simulation
```

## Failure Scenario

To demonstrate the CI/CD pipeline failure mechanism, the test threshold was temporarily modified:

```python
assert accuracy >= 0.99
```

The test was expected to fail if the model accuracy did not satisfy the threshold.

When the test job failed, the deployment job was skipped because deployment depends on the successful completion of the test job.

The original threshold was restored afterward:

```python
assert accuracy >= 0.80
```

The final pipeline was then triggered again.

## Benefits of CI/CD in MLOps

- Automates software testing.
- Detects errors early.
- Ensures code quality.
- Prevents deployment when tests fail.
- Reduces manual intervention.
- Improves reliability and consistency of ML applications.

## Conclusion

This project demonstrates the implementation of a basic CI/CD pipeline for a Machine Learning application using GitHub Actions. Automated testing and conditional deployment help ensure that only validated code proceeds to deployment.

The assignment illustrates the role of CI/CD in automating and improving the reliability of Machine Learning development workflows.
