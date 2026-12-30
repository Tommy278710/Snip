# Machine Learning and Data Practice Notebooks

A collection of notebooks covering introductory Python data handling, exploratory analysis and basic machine learning classification.

## Notebooks

### Python Data Handling Practice

Introduces NumPy arrays and Pandas DataFrames. Exercises include creating tabular data, inspecting rows, checking dataset dimensions, reviewing summary statistics and finding unique values.

[Open notebook](python_data_handling_practice.ipynb)

### Global COVID-19 Trends

Loads a COVID-19 dataset and plots cumulative confirmed cases over time. The CSV file is not included. Upload a dataset with `Date` and `Confirmed` columns when running the notebook.

[Open notebook](covid19_global_trends.ipynb)

### SMS Spam Classification

Trains a Multinomial Naive Bayes classifier using message text and bag-of-words features. The SMS dataset is not included. Upload a compatible `spam.csv` file with `v1` and `v2` columns.

[Open notebook](sms_spam_classification.ipynb)

## Setup

Use Python 3.11 or a compatible supported version:

```bash
python -m venv .venv
pip install -r requirements.txt
```

Open the notebooks in Jupyter or Google Colab. The two dataset-based notebooks prompt for a CSV upload.

## Repository Scope

These notebooks are learning exercises and experiments. They are not production applications. Dataset sources and evaluation methods should be recorded before using the results in a formal project.

## Repository

[View source code](https://github.com/Tommy278710/Snip)
