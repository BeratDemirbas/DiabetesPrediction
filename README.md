# Diabetes Progression

RAI2117307 Deep Learning Applications, Istanbul Medipol University, Fall 2026-2027
**Member:** Berat Demirbaş

My project predicts diabetes progression after one year with a small PyTorch neural network.

**Dataset:** scikit-learn Diabetes, 442 patients, 10 features. Split 70/15/15.

## Test results
| Model | MAE | RMSE | R² |
|---|---|---|---|
| Simple guess (training average) | 66.5 | 75.5 | -0.01 |
| Baseline (32 neurons, 200 epochs) | 48.4 | 63.0 | 0.30 |
| Improved (8 neurons, dropout, weight decay, best epoch) | 46.7 | 56.0 | 0.45 |

## Run
Open `diabetes_progression.ipynb` in Google Colab and choose Runtime > Run all.
