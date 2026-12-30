# Predicting recorded COVID-19 mortality

**Research question:** Can demographic characteristics and pre-existing medical conditions predict mortality among patients with COVID-19?

This is a supervised binary classification project in Python and scikit-learn, using Mexican COVID-19 surveillance data. It was completed as the advanced machine learning project of a data science certificate course.

**Main result:** a tuned Random Forest reached a ROC-AUC of 0.866 on 117,039 held-out patients. It identified 82% of recorded deaths, but only 35% of the patients it flagged had a recorded death. Age was by far the most important predictor.

This is a predictive study, not a causal one, and the model is not suitable for clinical use.

## Repository contents

| Path | Contents |
|---|---|
| `notebooks/covid19_mortality_prediction.ipynb` | Full analysis with saved outputs |
| `slides/covid19_mortality_presentation.pdf` | Presentation, viewable in the browser |
| `slides/covid19_mortality_presentation.pptx` | Presentation, original PowerPoint file |
| `figures/` | Figures taken from the notebook |
| `requirements.txt` | Package versions |

## Data

- **Source:** [COVID-19 Dataset on Kaggle](https://www.kaggle.com/datasets/meirnizri/covid19-dataset). The data is not stored in this repository. The notebook downloads it.
- **Original file:** 1,048,575 records and 21 columns, covering demographics, pre-existing conditions, care setting and date of death.
- **Study cohort:** 390,128 patients with a confirmed COVID-19 classification.
- **Outcome:** `MORTALITY`, derived from `DATE_DIED`. 1 = recorded death, 0 = no recorded death. The second group is not confirmed to have survived.
- **Class balance:** 52,385 recorded deaths (13.43%).

### Cohort selection

| Classification | Meaning | Decision |
|---|---|---|
| 1 | Confirmed by contact and clinical-epidemiological criteria | Included |
| 2 | Confirmed by a committee | Excluded: all 1,851 patients had died, so the classification depends on the outcome |
| 3 | Confirmed by a test | Included |
| 4–7 | Not confirmed, or test inconclusive | Excluded |

## Methods

### Variables excluded to prevent leakage

Leakage means giving the model information that would not be available when the prediction is made.

- `DATE_DIED` defines the outcome.
- `ICU` and `INTUBED` are interventions that can happen after the patient first presents. They were also about 72% missing, mainly because they do not apply to outpatients.
- `PNEUMONIA` and `PATIENT_TYPE` (outpatient or hospitalized) may reflect disease progression, and their timing is not recorded.

### Missing data

Codes 97, 98 and 99 mean "not applicable" or "unknown" and were converted to missing values.

- **Pregnancy:** males were given a separate "not applicable" category. Missing values in females were filled with the most common value in the training data.
- **Comorbidities:** 0.78% of patients had at least one missing value, and their recorded mortality was 27.1%, compared with 13.3% in patients with complete data. Removing them could bias the cohort, so values were imputed from the 5 most similar training patients (KNN), and a flag recorded that data had been missing.

### Validation

1. Stratified split: 70% training (273,089 patients) and 30% test (117,039 patients).
2. Stratified 5-fold cross-validation within the training set, used to compare and tune models.
3. Imputation, scaling and one-hot encoding were fitted on the training part of each fold only.
4. The test set was used once, for the final model.

### Models

Decision Tree, Logistic Regression and Random Forest were compared. All used balanced class weights because deaths were the minority class. ROC-AUC was the primary metric. Accuracy alone is misleading here: predicting "no recorded death" for everyone gives 86.6% accuracy and finds no deaths.

## Results

### Cross-validation (mean of 5 folds)

| Model | ROC-AUC | Recall | Precision | F1 |
|---|---|---|---|---|
| Decision Tree | 0.850 | 0.821 | 0.325 | 0.466 |
| Logistic Regression | 0.863 | 0.793 | 0.361 | 0.496 |
| Random Forest | 0.865 | 0.808 | 0.354 | 0.492 |
| Random Forest, tuned | 0.868 | 0.819 | 0.352 | 0.493 |

The tuned model uses 200 trees, a maximum depth of 15 and at least 10 patients per leaf. The difference between Logistic Regression and Random Forest is small.

### Final model on the test set

| ROC-AUC | Recall | Precision | F1 | Specificity | Accuracy |
|---|---|---|---|---|---|
| 0.866 | 0.824 | 0.349 | 0.490 | 0.761 | 0.770 |

![Confusion matrix on the test set](figures/confusion_matrix_test.png)

### Most important predictors

Permutation importance measures how much ROC-AUC falls when one variable is shuffled. It was calculated for the untuned Random Forest on 10,000 validation patients.

| Predictor | Fall in ROC-AUC |
|---|---|
| Age | 0.166 |
| USMER (treated in a respiratory disease monitoring unit) | 0.021 |
| Diabetes | 0.010 |
| Medical institution: Ministry of Health (SSA) | 0.007 |
| Hypertension | 0.006 |

![Age by mortality status](figures/age_by_mortality.png)

### Effect of the missing-data flag

Adding the flag changed overall cross-validated ROC-AUC very little (0.8642 to 0.8649). Among the 2,150 patients with missing comorbidity data, recall rose from 61.1% to 77.9%, and precision fell from 48.2% to 46.7%. This subgroup result is exploratory.

## Limitations

- "No recorded death" does not confirm survival, and follow-up time is not standardized.
- About two in three patients flagged by the model had no recorded death.
- `USMER` and medical institution describe where a patient was treated, not demographics or medical history. They may reflect access to care and surveillance practice.
- The model was not validated on another country, health system or time period.
- The original file has 1,048,575 records, which is exactly the number of data rows an Excel sheet can hold below a header. The public file may therefore be a truncated copy of a larger dataset.
- Predicted probabilities were not checked for calibration.

## Next steps

- External validation
- Choosing a decision threshold suited to a specific use
- Calibration and precision-recall analysis
- SHAP values to explain individual predictions

## How to run it

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook notebooks/covid19_mortality_prediction.ipynb
```

The notebook can also be opened in Google Colab, where it was developed. Results may differ slightly between package versions.

## Author

Melody Kasher
