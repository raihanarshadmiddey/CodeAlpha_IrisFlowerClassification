# Iris Flower Classification

**Raihan Arshad Middey.CodeAlpha Data Science Internship · Task 1**

Can four measurements identify an Iris species? This Python project trains a decision tree to classify flowers as *Iris setosa*, *Iris versicolor*, or *Iris virginica*. The model uses sepal length, sepal width, petal length, and petal width, all measured in centimeters.

## Run the project on Windows

1. Install [Python 3](https://www.python.org/downloads/windows/).
2. On GitHub, select **Code → Download ZIP** and extract the ZIP. Open the extracted folder that contains `Task 1.py` in VS Code.
3. Open **Terminal → New Terminal** in VS Code and run these commands in PowerShell.

```powershell
py --version
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install scikit-learn
.\.venv\Scripts\python.exe "Task 1.py"
```

If `py` is unavailable but `python --version` works, use `python` in the first two commands. The remaining commands use the virtual environment's Python directly, so activation is optional.

## Dataset and approach

The script loads the Iris dataset through scikit-learn's `load_iris()`. The dataset contains 150 samples across three species. The script trains on 120 samples and evaluates the model on the remaining 30. It uses `random_state=42` for both the train–test split and the decision tree so the example can be reproduced in the same software environment.

## What the script prints

| Output | What it shows |
| --- | --- |
| Accuracy | Percentage of test samples classified correctly |
| Classification report | Precision, recall, F1-score, and sample count for each species |
| Confusion matrix | Counts for each combination of actual and predicted species |
| Example prediction | The predicted species for measurements `[5.1, 3.5, 1.4, 0.2]` cm |

The script loads its data from scikit-learn, so you can run it without downloading a CSV file.

## Source code

[`Task 1.py`](Task%201.py) contains the complete workflow, from loading the dataset to predicting the species of a sample flower.
