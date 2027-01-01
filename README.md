# Heart Disease Prediction

This educational notebook uses logistic regression to classify the `TenYearCHD` label in a Framingham Heart Study dataset. It is not validated for clinical use or individual risk assessment.

## Run the notebook

```bash
git clone https://github.com/Kris-Zar/Heart-Disease-Prediction.git
cd Heart-Disease-Prediction
python -m pip install -r requirements.txt jupyterlab
python -m jupyter lab
```

Open [Heart Disease Prediction.ipynb](Heart%20Disease%20Prediction.ipynb). The data-loading cell reads the included `Heart_Disease.csv` from the notebook working directory. If it is missing, the error reports the expected path.

## Evaluation workflow

The notebook uses six features: sex, age, cigarettes per day, total cholesterol, systolic blood pressure, and glucose. It checks the required columns, numeric inputs, finite observed values, and both non-missing binary target labels. Missing feature values are allowed, but features with no observed training values are rejected. Unused columns are not required. It creates a stratified 70/30 split before fitting a pipeline with mean imputation, standardization and logistic regression. Each preprocessing step is fit on training data only, and the same pipeline transforms the holdout. The evaluation reports per-class precision and recall, accuracy, a training-majority baseline and a fixed-label confusion matrix. Average precision and a precision–recall curve summarize positive-class ranking across thresholds; the no-skill reference is the actual holdout positive-class prevalence. These are evaluation metrics, not validated individual risk probabilities.

## Historical results (before the pipeline correction)

The previous run used overall feature means, an unstratified split and an unscaled classifier. These metrics are retained for context, not claimed for the current pipeline.

| Saved test-set metric | Value |
| --- | ---: |
| Logistic regression accuracy | 85.69% |
| Always-predict-negative accuracy (1,084 / 1,272) | 85.22% |
| Positive-class recall | 6% |

The historical accuracy was close to the majority baseline and the model missed most positive cases. Run the revised notebook to obtain new holdout metrics; none are claimed here. A stratified holdout does not establish clinical validity or real-world performance.

[MIT License](LICENSE)
