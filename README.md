# Titanic - Machine Learning from Disaster

Predicting passenger survival for the [Kaggle Titanic Competition](https://www.kaggle.com/competitions/titanic) using various classification algorithms.

* **Latest Submission Date:** December 27, 2026
* **Best Performing Model:** Random Forest (`0.76076`)

## Model Performance (Kaggle Public Score)

| Model | Submission File | Accuracy Score |
| :--- | :--- | :--- |
| **Random Forest** | `submission_rf.csv` | **0.76076** |
| **Gradient Boosting** | `submission_gb.csv` | 0.75358 |
| **Support Vector Classifier (SVC)** | `submission_svc.csv` | 0.73444 |
| **XGBoost** | `submission_xgb.csv` | 0.74401 |

## Features Used

### Original Features
* `Pclass` — Ticket class (1st, 2nd, or 3rd)
* `Sex` — Passenger gender
* `Age` — Age in years
* `SibSp` — Number of siblings or spouses aboard
* `Parch` — Number of parents or children aboard
* `Fare` — Passenger fare
* `Embarked` — Port of embarkation

### Engineered Features
* `Title` — Extracted from passenger names (e.g., Mr, Mrs, Miss, Master)
* `FamilySize` — Total family members aboard (`SibSp` + `Parch` + 1)
* `IsAlone` — Binary flag indicating whether the passenger traveled solo
* `Deck` — Cabin deck level extracted from cabin numbers
* `TicketGroup` — Count of passengers sharing the same ticket number
* `FarePerPerson` — Adjusted fare divided by group/family size