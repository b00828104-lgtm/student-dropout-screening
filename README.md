# Student dropout screening at enrolment

How well can an adviser identify students at risk of dropping out in programmes the model has never seen? With limited time for reviews, how much does the allocation rule matter?

**[Open the analysis notebook](AML_student_dropout.ipynb)** · [Model comparison](reports/figures/model_tuning_comparison.png) · [Programme results](reports/figures/programme_comparison.png)

## Results

Logistic regression with the full feature set (FE3) achieved **0.5301 mean dropout average precision** and **0.6889 mean ROC-AUC** across five held-out programme groups. In a review of the highest-risk fifth of each fold, 57.35% of flagged students were recorded as dropouts, compared with 32.12% in the full sample. Those lists covered 35.68% of all recorded dropouts.

| Allocation rule | Students flagged under the 20% limit | Dropouts identified | Dropouts identified at 855 reviews |
|---|---:|---:|---:|
| Centralized | 884 | **507** | 489 |
| Proportional to programme size | 884 | 485 | 471 |
| Equal across programmes | 855 | 502 | **502** |

![Recorded dropouts identified under the original capacity and with the same number of students flagged in each fold](reports/figures/screening_comparison.png)

In the fifth fold, a programme with 12 students received 41 places under equal allocation. The policy left 29 places unused. Matching the workload reduced the other two lists in that fold from 164 to 135 students. Equal allocation then covered 13 more dropouts overall than centralized screening, with gains in three of five folds. The study measures retrospective coverage. It cannot establish how many dropouts outreach would prevent.

## Study design

- **Data.** The 4,424 records come from one institution. The outcome has three categories, Dropout, Enrolled and Graduate. The models use only information available at enrolment.
- **Modelling.** Sections 3–6 compare logistic regression, random forest and XGBoost across four feature sets. The outer folds hold out entire programmes. Three inner folds select hyperparameters, with preprocessing fitted inside each pipeline. The primary metric is mean dropout average precision.
- **Interpretation and screening.** Section 7 interprets a full-sample fit. Section 8 uses held-out predictions for all three screening policies. Sections 9–10 cover limitations and conclusions.
- **Limitations.** The indicator for a prior grade of 133.1 emerged from full-sample exploration. The same outer folds informed model choice. Independent validation is needed before applying the findings to other cohorts.

## Run the notebook

**Google Colab.** Upload [AML_student_dropout.ipynb](AML_student_dropout.ipynb) to Colab. The saved outputs are included for review. Run all cells in order to reproduce the workflow. The first code cell downloads the public CSV from UCI. No Drive mount or private data file is required.

**Local JupyterLab.** From this folder, use a Python 3.13 environment and run the following commands.

```bash
python -m pip install -r requirements.txt
python -m jupyterlab AML_student_dropout.ipynb
```

The notebook embeds all 16 charts. Three Colab figures are also included under `reports/figures/` for the project overview. Rerunning the plotting cells writes figures to that directory. The nested search in Section 6 is the most time-consuming step.

The saved Colab run reports scikit-learn 1.6.1 and XGBoost 3.4.1. The [local dependency file](requirements.txt) describes a separate verification environment with scikit-learn 1.6.1 and XGBoost 3.1.3. Some cross-validation scores and tuning results differed between runs. The selected logistic regression model's mean AP to four decimal places and the screening counts above agreed.

## Data and method references

- Realinho, V., Vieira Martins, M., Machado, J. and Baptista, L. (2021). [Predict Students' Dropout and Academic Success](https://doi.org/10.24432/C5MC89). UCI Machine Learning Repository. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The analysis groups 17 course codes into 15 programmes and derives three additional features in memory.
- [Boyett and Etzler, student dropout preprocessing](https://github.com/MemphisEtz/college-student-dropout-BoyettEtzler/blob/main/src/preprocessing.py) informed the age features.
- [Jethro, Student Dropout Predictor](https://github.com/jethro-dev235/student-dropout-predictor) informed the comparison of the three model families.
