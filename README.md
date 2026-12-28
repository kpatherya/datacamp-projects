# DataCamp machine learning projects

My notebooks for six guided projects from
[DataCamp](https://www.datacamp.com/blog/machine-learning-projects-for-all-levels)
and Kaggle, from classification with scikit-learn to time-series analysis.
Each notebook explains its steps inline.

| Folder | Task | Source |
| --- | --- | --- |
| [`01-classification-song-genre`](01-classification-song-genre/song-genre-notebook.ipynb) | Classify songs as rock or hip-hop | [DataCamp project 449](https://app.datacamp.com/learn/projects/449) |
| [`02-hotel-booking-demand`](02-hotel-booking-demand/hotel-notebook.ipynb) | Predict hotel booking cancellations | [DataCamp dataset](https://www.datacamp.com/workspace/datasets/dataset-python-hotel-booking-demand) |
| [`03-credit-card-approval`](03-credit-card-approval/credit-card-notebook.ipynb) | Predict credit card approval | [DataCamp project 558](https://app.datacamp.com/learn/projects/558) |
| [`04-loan-approval-predictor`](04-loan-approval-predictor/loan-notebook.ipynb) | Predict loan approval | [DataCamp dataset](https://www.datacamp.com/workspace/datasets/dataset-python-loans) |
| [`05-grocery-time-series`](05-grocery-time-series/store-sales.ipynb) | Time-series analysis of store sales | [Kaggle competition](https://www.kaggle.com/competitions/store-sales-time-series-forecasting) |
| [`06-blood-donor-prediction`](06-blood-donor-prediction/give-life.ipynb) | Predict whether a donor gives blood in a time window | [DataCamp project 646](https://app.datacamp.com/learn/projects/646) |

## Install

Tested with Python 3.11 on Linux. The CSV datasets are stored with Git LFS, so
install Git LFS before cloning; otherwise the CSV files are small pointer files
and the notebooks fail to load them.

```bash
git lfs install
git clone https://github.com/kpatherya/datacamp-projects.git
cd datacamp-projects
git lfs pull            # only needed if the repo was cloned before `git lfs install`

python3.11 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

The pins matter: the notebooks rely on pandas and NumPy behaviour from before
their 2.0 releases.

## Run

Each notebook reads its data from `datasets/` relative to its own folder, so
run it from that folder:

```bash
cd 03-credit-card-approval
jupyter nbconvert --to notebook --execute --output executed.ipynb credit-card-notebook.ipynb
```

Verified on CPU with the pinned versions:

- `03-credit-card-approval` runs top to bottom and reproduces the committed
  output (test accuracy 1.0, confusion matrix `[[103 0] [0 125]]`).
- `06-blood-donor-prediction` runs top to bottom.

Not verified: notebooks 01, 02, 04 and 05, because their CSV files are in Git
LFS and could not be downloaded on the test machine.

Note on `03-credit-card-approval`: the accuracy of 1.0 comes from label
leakage. `pd.get_dummies` turns the target column into two indicator columns,
and only the last one is split off as the label, so the other one stays in the
features.

## Layout

```text
NN-project-name/
  <notebook>.ipynb
  datasets/          Input data (CSV files tracked with Git LFS)
```
