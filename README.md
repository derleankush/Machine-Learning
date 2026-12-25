# Machine Learning Projects

Two small end-to-end projects: a trained scikit-learn model served through a Flask web form.

| Project | Predicts | Model | Data |
|---|---|---|---|
| [Medical insurance cost](Flask_Medical%20Insurance) | Yearly insurance charges | Linear regression | 1,338 records |
| [Student placement](Student%20Placement%20Prediction) | Whether a student gets placed | Logistic regression | 2,966 records |

**Tools:** Python, pandas, NumPy, scikit-learn, Matplotlib, Seaborn, Flask

## Results

Student placement, on a 20% test split (594 students), taking "placed" as the positive class:

| Accuracy | Precision | Recall |
|---|---|---|
| 76.9% | 78.4% | 81.0% |

The dataset contains many repeated rows, so some test rows also appear in training and the real-world score may be lower. The [notebook](Student%20Placement%20Prediction/project_app/college_place.ipynb) shows the exploration, training and evaluation. Its precision and recall cells treat "not placed" as the positive class, so those figures differ.

The insurance project includes the trained model and app, but not the training notebook, so no test score is reported.

## Run locally

```bash
pip install flask numpy scikit-learn

cd "Flask_Medical Insurance"        # or "Student Placement Prediction"
python interface.py
```

Open http://localhost:5055. Run one app at a time, because both use the same port.

## What I would improve

- Remove duplicate rows before splitting the placement data
- Add input validation to both forms
- Compare against tree-based models with cross-validation
