# Practice 20 — Decision Trees and Random Forests

Predict whether annual income exceeds $50,000 using the Adult Census Income dataset in `adult_income.csv`.

The notebook compares logistic regression, decision trees, bagging and random forests. It covers Gini impurity, cross-validation, out-of-bag accuracy and permutation importance.

## Run locally

From this directory, run the following commands in a Python environment.

```sh
python -m pip install -r requirements.txt
python -m jupyter lab Practice_20_Trees_RandomForest.ipynb
```

Run all cells in order. The small forests can produce warnings because some observations have no out-of-bag votes.
