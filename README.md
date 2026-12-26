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

## What the saved run shows

The notebook uses six features: sex, age, cigarettes per day, total cholesterol, systolic blood pressure, and glucose. It fills missing values with overall feature means, then creates an unstratified 70/30 split. A scaler is fitted afterward, but the classifier uses the original, unscaled split.

| Saved test-set metric | Value |
| --- | ---: |
| Logistic regression accuracy | 85.69% |
| Always-predict-negative accuracy (1,084 / 1,272) | 85.22% |
| Positive-class recall | 6% |

The accuracy is close to the majority baseline and the model missed most positive cases. A stronger evaluation would split first, fit preprocessing on training data only, and report precision and recall on held-out data.

[MIT License](LICENSE)
