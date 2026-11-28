# Heart Failure Prediction

This project compares three classifiers that predict whether a death was recorded during follow-up for patients who already had heart failure. The notebook walks through data inspection, a baseline model, and evaluation with confusion matrices.

## Dataset and method

- **Dataset:** 299 patient records, 13 columns, and zero missing values detected by pandas.
- **Target:** `DEATH_EVENT`. Class `1` means a death was recorded during follow-up. Class `0` means no death was recorded during that patient's follow-up.
- **Inputs:** 11 features. I excluded `time` because the total follow-up duration is only known after follow-up.
- **Evaluation:** A stratified 80/20 train/test split with `random_state=42`. All three models were evaluated on the same 60 test records. Logistic regression used a standardization pipeline fitted on the training data.

## Results

| Model | Test accuracy | Class 1 recall | False positives | False negatives |
| --- | ---: | ---: | ---: | ---: |
| Majority-class baseline | 68.3% | 0.0% | 0 | 19 |
| Logistic regression | 70.0% | 36.8% | 6 | 12 |
| Decision tree (depth 3) | **78.3%** | **52.6%** | 4 | 9 |

The decision tree performed best on this split. It caught 10 of the 19 recorded deaths and missed 9. The baseline's 68.3% accuracy came entirely from correctly predicting the 41 class-0 records, which shows why I reported recall alongside accuracy. These results describe one held-out split of a small dataset.

## Run locally

1. Install the dependencies with `pip install pandas scikit-learn notebook`.
2. Place `heart_failure_clinical_records_dataset.csv.xls` next to `heart_failure_prediction.ipynb`. The file contains comma-separated text and the notebook loads it with `pd.read_csv()`.
3. Launch Jupyter with `jupyter notebook`, open [heart_failure_prediction.ipynb](heart_failure_prediction.ipynb), and run the cells in order.

## Credits

- [Heart Failure Clinical Records dataset documentation](https://ehrdata.readthedocs.io/en/stable/api/data/ehrdata.dt.heart_failure.html)
- [Beginner Data Science Projects](https://github.com/tkarim45/Beginner-Data-Science-Projects), the starting point for this project.
