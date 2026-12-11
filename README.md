# Freight Rate Prediction

## Project Overview

This project predicts the total transportation cost of freight shipments using historical shipment data, geographic information, equipment types, distance, weight, and calendar features.

The main implementation is `freight_rate_prediction.ipynb`, containing 69 cells organized into 17 sections. The notebook includes data exploration, visualization, preprocessing, feature engineering, model training, prediction, evaluation, and executed results.

The selected model is CatBoost Regression, which predicts the rate per mile and converts it into the total shipment price.

## Repository Structure

| File | Description |
| --- | --- |
| `freight_rate_prediction.ipynb` | Complete executed machine learning notebook |
| `validation_predictions.csv` | Final predictions for all 12,000 validation shipments |
| `README.md` | Project documentation and execution instructions |
| `requirements.txt` | Required Python dependencies |
| `.gitignore` | Excludes local datasets, environments, and generated artifacts |

## Dataset

| Dataset | Records | Period |
| --- | ---: | --- |
| Development | 48,000 | January–October 2025 |
| External Validation | 12,000 | November–December 2025 |
| December Scenario | 31 | December 2025 |

Obtain the original assessment files separately and place them inside an `inputs/` directory:

- `train-test.csv` (or `train_test.csv`)
- `validation.csv`
- `validation-predictions-template.csv` (or `validation_predictions_template.csv`)
- `december-chart-inputs.csv` (or `december_chart_inputs.csv`)
- `score.py`

Provide only one variant of each filename. Use the original blank templates rather than populated prediction files.

The original input files are not included in this repository.

## Installation and Execution

The project was tested on Windows using Python 3.12.0.

Create a virtual environment and install the dependencies:

```powershell
py -3.12 -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Register the Jupyter kernel and launch the notebook:

```powershell
.venv\Scripts\python.exe -m ipykernel install --prefix .venv --name freight --display-name "Freight Python"
.venv\Scripts\python.exe -m jupyterlab freight_rate_prediction.ipynb
```

Select the Freight Python kernel, restart the kernel, and run all cells.

Alternatively, execute the notebook from the command line:

```powershell
.venv\Scripts\python.exe -m jupyter nbconvert --to notebook --execute freight_rate_prediction.ipynb --ExecutePreprocessor.kernel_name=freight --ExecutePreprocessor.timeout=900 --output freight_rate_prediction.executed.ipynb
```

Run these commands from the repository directory.

The notebook is a standalone implementation and does not require previously trained models, historical artifacts, or additional project source modules.

A complete execution performs 18 evaluation fits across three data partitions and one final model fit. The full historical hyperparameter search is not repeated.

## Exploratory Data Analysis

The main findings from data exploration were:

- Distance has a strong relationship with total shipment price.
- The target distribution is right-skewed, with a small number of unusually expensive shipments.
- The development dataset contains 300 missing weights and 292 negative weights.
- External validation includes cities and transportation routes not observed in the development dataset.
- The availability and provenance of `quote_signal` and `market_index` are uncertain.

## Data Preprocessing and Feature Engineering

The preprocessing workflow includes:

- Equipment-specific median imputation for missing and invalid weights, with a global fallback.
- Separate missing-weight and invalid-weight indicators.
- Training-only categorical vocabularies and unknown-category handling.
- Geographic coordinate recovery using training-only city lookups.
- Logarithmic distance transformation.
- Day-of-week and weekend features.

The identifier, target, prediction output, `quote_signal`, and `market_index` are excluded from model inputs.

Two feature sets were evaluated:

- Core features: 10 features.
- Geographic features: 16 features.

Ridge Regression uses sparse one-hot encoding and numerical scaling fitted exclusively on training data. Tree-based models do not require numerical scaling.

All learned preprocessing statistics are fitted independently on the corresponding training partition to prevent data leakage.

## Training and Validation Strategy

Chronological validation was used instead of random splitting to better represent predictions for future shipments.

| Evaluation | Training Period | Evaluation Period | Evaluation Records |
| --- | --- | --- | ---: |
| Earlier Tuning | January–June | July–August | 9,671 |
| Primary Temporal | January–August | September–October | 9,523 |
| City Stress Test | January–August, excluding four cities | September–October | 1,470 |

The city stress test evaluates generalization to previously unseen cities.

The primary holdout informed model selection. The city stress test overlaps with the primary holdout and should not be interpreted as independent evaluation evidence.

## Models Evaluated

- Global Median Baseline
- Equipment Rate-per-Mile Baseline
- Ridge Regression
- LightGBM
- CatBoost

The historical development process included 39 experiments covering baseline models, model configurations, target formulations, feature combinations, and frozen evaluations.

The complete notebook reproduces the selected frozen evaluation configurations.

## Model Comparison

| Model | Primary MAE ($) | Primary RMSE ($) | City Stress MAE ($) |
| --- | ---: | ---: | ---: |
| **CatBoost — Selected** | **97.62** | 630.81 | **146.62** |
| CatBoost — Alternative | 97.73 | 630.85 | 148.70 |
| LightGBM | 99.96 | 631.16 | 152.44 |
| Ridge Regression | 106.83 | **630.60** | 155.95 |
| Equipment RPM Baseline | 229.10 | 670.66 | 349.50 |
| Global Median Baseline | 1,148.92 | 1,569.42 | 1,627.73 |

CatBoost was selected because it achieved the lowest MAE in both the primary temporal evaluation and the unseen-city stress test.

Compared with the equipment rate-per-mile baseline, CatBoost reduced MAE by 57.39% in the primary evaluation and 58.05% in the city stress test.

Ridge Regression achieved a slightly lower RMSE, demonstrating that CatBoost did not outperform every alternative on every metric.

## Selected Model Performance

| Metric | Result |
| --- | ---: |
| MAE | $97.62 |
| MSE | 397,921.53 dollars squared |
| RMSE | $630.81 |
| R² | 0.8291 |
| WAPE | 4.08% |
| Median APE | 1.52% |
| Mean Signed Error | -$48.38 |

### Regression Tolerance Analysis

| Absolute Percentage Error Threshold | Predictions Within Threshold |
| --- | ---: |
| 5% | 95.30% |
| 10% | 98.48% |
| 20% | 98.49% |

Approximately 95.30% of the 9,523 primary holdout predictions were within 5% of the actual shipment price.

These percentages represent regression tolerance coverage, not classification accuracy or hidden external validation performance.

## Final Model Configuration

| Hyperparameter | Value |
| --- | --- |
| Algorithm | CatBoostRegressor |
| Target | Rate per mile |
| Loss Function | MAE |
| Iterations | 791 |
| Depth | 4 |
| Learning Rate | 0.05 |
| L2 Leaf Regularization | 10 |
| Maximum CTR Complexity | 1 |
| Random Seed | 42 |
| Training Device | CPU |
| Thread Count | 2 |

The selected model was refitted on all 48,000 labeled development records using fresh preprocessing.

Predicted rates per mile are multiplied by shipment distance exactly once to obtain total shipment prices. Nonfinite predictions are rejected, and a minimum positive prediction of $0.01 is enforced.

External validation and December scenario records are never used for model fitting.

## Final Predictions and Official Scorer

The submitted `validation_predictions.csv` contains exactly 12,000 predictions and the following columns:

```text
load_id,predicted_rate
```

All required identifiers and the original template order are preserved.

The notebook also generates the 31 December scenario predictions and runs the supplied official scorer.

Generated local files are stored in `outputs/`, including:

- `validation_predictions.csv`
- `december_chart_inputs.csv`
- Trained model and preprocessing state
- Evaluation metrics and prediction diagnostics
- `scorer_results/candidate_december.png`

To run the official scorer manually:

```powershell
.venv\Scripts\python.exe inputs/score.py --predictions outputs/validation_predictions.csv --december-predictions outputs/december_chart_inputs.csv --output-dir outputs/scorer_results
```

The official scorer successfully validated all 12,000 final predictions and all 31 December predictions and generated the required chart.

The executed notebook displays the evaluation results and December prediction chart directly.

Scorer success confirms output validity and chart generation, not predictive accuracy against hidden validation labels.

## Reproducibility

The complete notebook was executed successfully in a newly installed Python 3.12.0 environment.

Reproduction checks confirmed:

- Equivalent training and evaluation partitions.
- Identical preprocessing behavior.
- Identical effective final model parameters.
- Maximum prediction difference of 0.0 across all 12,000 validation predictions.
- Maximum prediction difference of 0.0 across all 31 December predictions.
- Successful official scorer execution.

The original implementation also passed 78 automated tests in a separate local reference copy. These tests are not required to execute the standalone notebook.

An optional local file, `private_reference/historical_experiments.csv`, supports the historical experiment audit. It is not required for training, evaluation, or final prediction generation.

## Limitations

- Extreme-price shipments remain the primary source of large prediction errors.
- The largest 1% of primary absolute errors account for approximately 53.16% of total absolute error.
- Performance on unseen cities remains less certain than performance on familiar routes.
- November and December validation labels are unavailable.
- The weekly December prediction pattern reflects weekday features and fixed shipment characteristics rather than learned annual market seasonality.
- Internal evaluation results do not guarantee equivalent performance on the hidden external validation dataset.

## Technologies

Python, Jupyter Notebook, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, CatBoost, and LightGBM.

## Data Access

This repository is prepared for the assessment reviewers. Original assessment datasets, trained model binaries, and internal generated artifacts should not be redistributed without authorization.
