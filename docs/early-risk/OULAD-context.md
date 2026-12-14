# OULAD project references

## Current assignment

The brief in [Projet_OULAD_ML.pdf](<C:/Users/aymen/Downloads/Projet_OULAD_ML.pdf>) matches the text of the copy in the classroom archive. It asks whether early online activity and assignment submissions help identify more future failures or withdrawals than profile information alone at the same alert budget.

- Each row represents one active enrollment, keyed by `id_student`, `code_module` and `code_presentation`. The positive class includes Fail and Withdrawn. The negative class includes Pass and Distinction.
- The prediction point and alert budget are open decisions. Week four and 10% are examples from the brief.
- The comparison holds the algorithm, prediction point and enrollments fixed. All enrollments for one student belong in the same split. Preprocessing is fitted within each training fold.
- The final evaluation includes average precision, a precision–recall curve, precision, recall, a confusion matrix and counts of missed cases, false alerts and additional cases caught.
- The deliverables are a reproducible notebook, a 3–4 page report, a join diagram and a feature dictionary.

## Classwork

The [classroom archive](<C:/Users/aymen/Downloads/Machine-Learning-Classroom.zip>) contains lectures, labs, exercises, submissions and project materials. These files under `My submissions/` are particularly relevant.

| Notebook | Relevant material |
| --- | --- |
| `Logistic_Regression_Lab1 (Aymen Abdelmoumen LAB 21_11_2026).ipynb` | Scaling, logistic regression, probabilities, precision–recall curves, average precision and confusion matrices |
| `24_11_2026.ipynb` | Choosing K for KNN with five-fold cross-validation |
| `(UNFINISHED)Decisiontree_Aymen_Abdelmoumen_GA.ipynb` | Decision trees and grid search, marked unfinished |
| `Aymen_Abdelmoumen_Lab3_Bagging_boosting_random_forest.ipynb` | Tree pruning, bagging, random forests and AdaBoost |

The classification lectures are `Lectures/ChapII_ML3.pdf` and `Lectures/ChapIII_non_parametric_ML2611_05_12.pptx.pdf`.

## Last year's work

The [2025–26 report](<C:/Users/aymen/Downloads/Comparative Analysis and Critical Evaluation OULAD Dataset.pdf>) compared classical preprocessing, LLM-assisted preprocessing and automated profiling across 32,593 enrollments. The prediction task used all four final outcomes.

- Pages 6 and 9 report 85.09% accuracy for the classical model and about 72% after removing `is_active`. That flag used eventual withdrawal status. For early prediction, registration dates determine eligibility at the cutoff and subsequent withdrawal belongs in the outcome.
- Page 8 reports associations between outcomes and clicks, active days, submissions and prior attempts. A candidate finding to recheck on training data is whether students with fewer early active days have higher risk. This could justify keeping zero-activity enrollments and explicitly recording zero active days.
- Page 11 reports 1,111 missing `imd_band` values. This is another candidate for training-only verification when deciding how to encode missing values.

The [GitHub fork](https://github.com/Aymen-Ab-26/OULAD_Dataset_ML) contains the earlier joins and aggregations in `notebooks/classical_preprocessing.ipynb` and the profiling analysis in `notebooks/profiling.ipynb`. The original aggregates cover the full course. Early features need date filters before aggregation.
