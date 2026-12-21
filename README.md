# CodeAlpha_DiseasePrediction

Heart disease prediction using Logistic Regression and Random Forest
## Data
UCI Heart Disease dataset: 303 patients, 13 features. Target converted to disease / no disease.

## Method
- 80/20 stratified train-test split
- Missing values filled with the most frequent value
- Compared Logistic Regression and Random Forest

## Results
| Model | Accuracy | Recall (disease) | ROC-AUC |
|---|---|---|---|
| Logistic Regression | 87% | 0.93 | 0.95 |
| Random Forest | 90% | 0.96 | 0.95 |

## Limitation
Small dataset, so results may change with a different split. This is a learning project, not a diagnostic tool.
