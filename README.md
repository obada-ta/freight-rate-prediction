# Freight Rate Prediction

The main implementation is `freight_rate_prediction.ipynb`: 69 cells in 17 sections. It contains the actual preprocessing, model initialization, training, prediction and evaluation code. It does not import a project `src` package or require saved models or historical artifacts.

## Inputs

Obtain the authorized assessment files separately and put these originals in `inputs/`:

- `train-test.csv` (or `train_test.csv`): 48,000 labeled development rows.
- `validation.csv`: 12,000 unlabeled rows.
- `validation-predictions-template.csv` (or `validation_predictions_template.csv`).
- `december-chart-inputs.csv` (or `december_chart_inputs.csv`): the original blank scenario.
- `score.py`: the original official scorer.

Provide only one variant of each filename. Do not use populated output files as inputs. No assessment files are distributed in this repository.

## Installation and execution

Tested on Windows with Python 3.12.0. Create a fresh environment from this folder:

```powershell
py -3.12 -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
.venv\Scripts\python.exe -m ipykernel install --prefix .venv --name freight --display-name "Freight Python"
.venv\Scripts\python.exe -m jupyterlab freight_rate_prediction.ipynb
```

Select Freight Python, restart the kernel, and run all cells. For command-line execution of the same primary implementation:

```powershell
.venv\Scripts\python.exe -m jupyter nbconvert --to notebook --execute freight_rate_prediction.ipynb --ExecutePreprocessor.kernel_name=freight --ExecutePreprocessor.timeout=900 --output freight_rate_prediction.executed.ipynb
```

Run from this repository directory. The supplied notebook has intentionally cleared outputs. A full run trains 18 evaluation fits of six frozen configurations across three partitions and one final model. It takes several minutes; model training uses two CPU threads. The complete historical hyperparameter search is not rerun.

## Methodology

Earlier tuning uses January-June training and July-August evaluation. Primary evaluation uses January-August training and September-October holdout. The city stress test removes four deterministically selected cities from primary training and evaluates later loads involving those cities. It overlaps the primary holdout. Holdout results informed the previously approved model choice and are not an untouched post-selection estimate.

Each partition independently learns equipment/global weight medians, category vocabularies and geographic lookups. Missing and invalid weights have separate flags. Coordinates use supplied valid pairs, then training city lookups, then training endpoint medians. Target, output, ID, quote_signal and market_index are excluded. Core features number 10; geographic features number 16. Ridge uses sparse one-hot encoding and training-only scaling; trees do not use scaling.

Models include Global Median, Equipment RPM, Ridge, LightGBM and two frozen CatBoost configurations. MAE, MSE, RMSE, R-squared, WAPE, median APE and signed error are calculated on total prices. Coverage within 5%, 10% and 20% APE is a regression tolerance metric, not classification accuracy.

The approved final CatBoost uses geographic inputs and unweighted rate per mile, MAE, iterations=791, depth=4, learning_rate=0.05, l2_leaf_reg=10, max_ctr_complexity=1, random_seed=42, thread_count=2, CPU. It fits fresh preprocessing and the model on all 48,000 development rows. Predicted RPM is multiplied by distance exactly once and floored at $0.01; nonfinite predictions are rejected. Validation and December never participate in fitting.

## Verified evaluation

The notebook reproduced these frozen Phase 3 comparisons. Primary evaluation contains 9,523 September-October shipments; city stress contains 1,470 overlapping primary shipments and is not independent evidence.

| Model | Primary MAE ($) | Primary RMSE ($) | City stress MAE ($) |
| --- | ---: | ---: | ---: |
| CatBoost approved | 97.62 | 630.81 | 146.62 |
| CatBoost alternative | 97.73 | 630.85 | 148.70 |
| LightGBM | 99.96 | 631.16 | 152.44 |
| Ridge RPM | 106.83 | 630.60 | 155.95 |
| Equipment RPM | 229.10 | 670.66 | 349.50 |
| Global Median | 1148.92 | 1569.42 | 1627.73 |

Approved CatBoost primary results: MAE $97.619994, MSE 397,921.532329 dollars squared, RMSE $630.810219, R-squared 0.829133, WAPE 4.080336%, median APE 1.516256%, and mean signed error -$48.378373 (predicted minus observed).

| Absolute percentage error threshold | Primary predictions within threshold |
| --- | ---: |
| 5% | 95.295600% |
| 10% | 98.477371% |
| 20% | 98.487871% |

These are regression tolerance metrics, calculated as the percentage with absolute error divided by observed price at or below the threshold. They are neither classification accuracy nor hidden external validation results.

Phase 4 verification used the previous implementation and existing environment. In Phase 5, all 69 notebook cells executed without errors in a newly installed Python 3.12.0 environment. Partitions, preprocessing and effective final parameters matched the reference. Maximum prediction difference was **0.0 for all 12,000 validation rows and all 31 December rows**. The official scorer passed. The 78 existing tests passed in a separate local reference copy; test files are not required or included here. The output-cleared notebook has the same source as that executed copy; a second full run of the stripped copy was not performed.

The repository contains exactly the notebook, this README, requirements.txt and .gitignore.

## Outputs and scorer

Generated local files are in `outputs/`, including `validation_predictions.csv`, `december_chart_inputs.csv`, preprocessing state, model, holdout metrics, diagnostics and the official chart `scorer_results/candidate_december.png`. The notebook preserves template ID order and verifies model reload and CSV serialization. Its final cell runs the original scorer automatically. To rerun it manually:

```powershell
.venv\Scripts\python.exe inputs/score.py --predictions outputs/validation_predictions.csv --december-predictions outputs/december_chart_inputs.csv --output-dir outputs/scorer_results
```

The official scorer validates files and generates a chart; hidden-label accuracy is unavailable. The December weekly pattern follows weekday features and is not an estimated annual seasonal effect. Extreme-price underprediction remains a limitation.

## Historical evidence and privacy

The local study copy may optionally read `private_reference/historical_experiments.csv` to display and compare the 39 verified historical results (27 earlier experiments plus 12 frozen evaluations). This optional file does not affect training or prediction and is omitted here. Without it, that display/audit is skipped and the complete workflow still executes.

Keep inputs, executed notebooks, row-level results, model binaries and internal artifacts private. Clear all notebook outputs and execution counts before sharing the main notebook; .gitignore cannot remove outputs embedded inside it. This folder is prepared for candidate review only. Nothing has been published or submitted.
