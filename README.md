# Diabetes Risk Screening

A K-nearest-neighbors classifier for the Pima Indians diabetes table. The notebook `diabetes_risk_screening.ipynb` was executed with seed 42. A view link is in `COLAB_LINK.txt`.

## Data

`diabetes.csv` has 768 rows and 8 clinical features plus `Outcome`. There are no blank cells. Zeros in glucose, blood pressure, skin thickness, insulin, and BMI are treated as missing. Insulin is missing for 374 rows and skin thickness for 227. Medians and scaling are fit on the training rows only.

## Model

Odd values of k from 1 to 21 are compared with 5-fold cross-validation on the training set, scored by the F1 of the diabetes class. The selected k is 15. The test split is 20 percent and stratified.

## Test result

On 154 held-out patients:

- Accuracy 0.7403, against 0.6494 for always predicting no diabetes.
- Confusion matrix: 84 true negatives, 16 false alarms, 30 caught diabetes cases, 24 missed cases.
- Diabetes precision 0.6522, recall 0.5556, F1 0.6000, ROC AUC 0.8068.

## Technology stack

- Python 3
- Pandas
- scikit-learn
- Matplotlib

## Run

```bash
pip install pandas scikit-learn matplotlib
```

Open `diabetes_risk_screening.ipynb` from this folder so `diabetes.csv` is found.
