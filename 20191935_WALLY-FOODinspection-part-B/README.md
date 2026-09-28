# Chicago Food Inspection: Predictive Modeling

# Food Inspection Predictive Modeling & Evaluation (Part B)

**Repository:** `20191935_WALLY-FOODinspection-part-B`  
**Author / Student:** `yangewali6474-oss`  
**Execution Environment:** Python 3.12 (`.venv`)  

This project develops and evaluates binary classifiers for food inspection outcomes in Chicago. The unit of analysis is one food establishment; the target is `failed_inspection` (`1` = fail, `0` = pass).

The Part B workflow compares classifiers using a leakage-safe preprocessing and validation strategy, then evaluates the selected model on the held-out test data. The notebook also examines model errors, subgroup behavior, limitations, and appropriate use. Predictions are decision support for inspection triage, not a substitute for an inspection or a basis for automated enforcement.

## Project Files

- `notebooks/03_partB_predictive_modelling.ipynb`: data checks, preprocessing, model comparison, evaluation, and analysis.
- `data/processed/`: training and held-out test features and labels (`X_train.csv`, `y_train.csv`, `X_test.csv`, `y_test.csv`).
- `notebooks/frozen_food_inspection_pipeline.joblib`: saved pipeline artifact.
- `reports/partC_results_summary.ipynb`: Part C limitations and appropriate-use summary.
- `figures/final_figures.ipynb` and `figures/figures/`: figure notebook and its supporting figures.

## Run the Modeling Notebook

Use Python with Jupyter and the packages used by the notebook:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install numpy pandas scikit-learn imbalanced-learn seaborn matplotlib jupyter
jupyter lab
```

Open `notebooks/03_partB_predictive_modelling.ipynb` in Jupyter. Before running it, update the `data_given` setting near the start of the notebook to point to this project's `data/processed` directory; the current notebook contains a machine-specific absolute path. Run the notebook from top to bottom. The modeling workflow uses the training files for fitting and validation and reserves the test files for final evaluation.

## Data Notes

The processed split files are expected under `data/processed/`. The notebook documents nine predictors, including geographic coordinates, inspection year, risk, facility type, ZIP code, inspection reason, and binary indicators. Check the notebook's feature definitions and data checks before interpreting any results.


---

## Executive Summary (Cover Page)

### 1. ISSUE
Municipal health departments require an efficient mechanism to route health inspectors to food establishments presenting active public health hazards. Deploying automated predictive models without diagnostic auditing risks missing severe violations, compromising public safety, or reinforcing historical enforcement biases.

### 2. MODEL
A frozen **Logistic Regression model** pipeline was evaluated on a holdout test dataset ($N = 2,000$). The pipeline relies on static facility categories, historical inspection records, and location-derived features using a fixed default classification threshold of $0.50$.

### 3. OUTCOME
At the $0.50$ decision boundary, the model exhibits a total **majority-class collapse**:
* **Accuracy:** $77.10\%$ (achieved entirely by predicting $100\%$ of facilities as compliant)
* **Class-1 Recall:** $0.0000$ (False Negative Rate = $100.0\%$, missing all $458$ true violations)
* **F1-Score:** $0.0000$
* **ROC-AUC:** $0.6043$ (indicates slight underlying discriminative signal over random chance)

Major error patterns stem from **Categorical Masking** ($214$ missed hazards in routine restaurant canvass inspections) and **Historical Anchoring** ($89$ missed hazards in complaint inspections due to prior clean records).

### 4. IMPLICATION
* **Hard Threshold Deployment:** Deploying hard binary classification at $0.50$ completely blindfolds municipal oversight to active violations.
* **Appropriate Use:** The model is suitable **only** as a probabilistic risk-ranking tool ($\text{ROC-AUC} = 0.6043$) to assist inspectors in ordering daily routes via relative percentile bands.
* **Inappropriate Use:** The model must **never** be used for automated administrative enforcement, permit suspensions, or mandatory licensing decisions.

### 5. CONCLUSION
The frozen model **fails to improve upon the baseline model** in operational capacity at hard decision thresholds. While the probabilistic outputs retain slight ranking ability, hard automated decisions create severe public health vulnerabilities. Future iterations require post-hoc probability calibration (Platt scaling), dynamic thresholding, and real-time operational features.

---

## Repository Structure

```text
20191935_WALLY-FOODinspection-part-B/
├── data/
│   └── processed/                # Preprocessed test sets & saved models
├── figures/                      # Generated evaluation artifacts
│   ├── confusion_matrix.png      # Matrix showing zero True Positives
│   ├── roc_curve.png             # Receiver Operating Characteristic plot
│   └── error_crosstab.png        # False Negatives by facility & reason
├── notebooks/
│   └── 03_partB_predictive_modelling.ipynb   # Master evaluation notebook
├── reports/
│   ├── partC_results_summary.ipynb # Part C summary notebook
│   └── partC_results_summary.md    # Executive summary report
├── .gitignore                    # Environment & cache exclusion rules
├── AI_USE_LOG.md                 # AI interaction declaration log
└── README.md                     # Project overview and workflow evidence