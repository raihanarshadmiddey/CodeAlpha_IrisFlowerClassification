# Iris Flower Classification

A supervised machine learning project that predicts the species of an
Iris flower from four measurements using a Decision Tree Classifier.

## Project Overview

This project uses the built-in Iris dataset provided by
**Scikit-learn**. The model classifies each flower into one of three
species:

-   Setosa
-   Versicolor
-   Virginica

The input features are sepal length, sepal width, petal length, and
petal width (all measured in centimetres).

## Project Objectives

-   Load and explore the Iris dataset.
-   Split the dataset into training and testing sets.
-   Train a Decision Tree classification model.
-   Predict flower species from measurements.
-   Evaluate the model using accuracy, a classification report, and a
    confusion matrix.
-   Predict the species of a new sample.

## Technologies Used

-   Python 3
-   Scikit-learn
-   Visual Studio Code or Jupyter Notebook

## Repository Structure

``` text
Iris-Flower-Classification/
├── iris_classification.py
└── README.md
```

## Dataset

The project uses `load_iris()` from `sklearn.datasets`, so a separate
dataset download is **not required**.

The dataset contains 150 samples, 4 numerical features, and 3 target
classes.

  Feature        Description
  -------------- ---------------------
  Sepal length   Length of the sepal
  Sepal width    Width of the sepal
  Petal length   Length of the petal
  Petal width    Width of the petal

## Installation

1.  Install Python 3 if it is not already installed.

2.  Clone this repository:

    ``` bash
    git clone https://github.com/YOUR-USERNAME/Iris-Flower-Classification.git
    ```

3.  Move into the project directory:

    ``` bash
    cd Iris-Flower-Classification
    ```

4.  (Recommended) Create and activate a virtual environment:

    **Windows**

    ``` bash
    python -m venv .venv
    .venv\Scripts\activate
    ```

    **macOS / Linux**

    ``` bash
    python3 -m venv .venv
    source .venv/bin/activate
    ```

5.  Install the required library:

    ``` bash
    python -m pip install scikit-learn
    ```

## Run the Project

Run the following command from the project directory:

``` bash
python iris_classification.py
```

If your system uses `python3`, run:

``` bash
python3 iris_classification.py
```

## Model Workflow

1.  **Load data:** Load the Iris dataset with `load_iris()`.
2.  **Prepare features and labels:** Use the four flower measurements as
    `X` and the species labels as `y`.
3.  **Split data:** Use `train_test_split()` with an 80:20
    training/testing split and `random_state=42`.
4.  **Train:** Fit a `DecisionTreeClassifier` on the training data.
5.  **Predict:** Generate predictions for the test set.
6.  **Evaluate:** Calculate accuracy, classification metrics, and the
    confusion matrix.
7.  **Test a sample:** Predict the species for the sample
    `[5.1, 3.5, 1.4, 0.2]`.

## Evaluation

The script reports:

-   **Accuracy:** Overall proportion of correct predictions.
-   **Classification report:** Precision, recall, F1-score, and support
    for each class.
-   **Confusion matrix:** Counts of correct and incorrect predictions
    for each species.

The exact evaluation results are produced when the script runs. They
depend on the dataset split and model configuration; do not assume a
particular accuracy without running the code.

## Example Prediction

The script includes this sample input:

``` python
sample = [[5.1, 3.5, 1.4, 0.2]]
```

The model predicts a species label for this sample and prints the
corresponding class name.

## Future Improvements

-   Visualize the decision tree.
-   Compare Decision Tree performance with other classification
    algorithms.
-   Add cross-validation and hyperparameter tuning.
-   Save the trained model for later use.
-   Build a simple web interface for predictions.

## Author

**YOUR NAME**

Update this section with your name and, if desired, your GitHub profile
link.

## License

This project is available for educational use. Add a license file if you
want to specify formal reuse and distribution terms.
