# ChurnApp_Models 📊🧠

Jupyter notebooks used to train and evaluate the classification models behind **[ChurnApp](https://github.com/Patricia-Sanchez-M/ChurnApp)**.  
All models predict **customer churn (Yes/No)** on the Telco Customer Churn dataset.

---

## 📁 Repository structure

- `churn_EDA.ipynb`  
  Exploratory Data Analysis: cleaning, feature understanding and first insights about churn.

- `churn_CART.ipynb`  
  Training and tuning of a **CART Decision Tree classifier**:
  - Supervised **classification** model (`churn` vs `no churn`).
  - Tree depth and `min_samples_leaf` tuned to control overfitting.
  - **Cost-complexity pruning** applied using `ccp_alpha` to simplify the tree.
  - Final model exported as:
    - `churn_DecisionTreeClassifier.pkl`
    - `churn_DecisionTreeClassifier_columns.pkl`
    - `DecisionTreeClassifier_metrics.csv`
    - `confusion_matrix_DecisionTreeClassifier.json`

- `churn_ensembles_RandomForest.ipynb`  
  Training of a **Random Forest classifier**:
  - Ensemble of decision trees for churn classification.
  - Main hyperparameters explored: `n_estimators`, `max_depth`, `max_features`, `min_samples_split`, `class_weight`.
  - Model selected by cross-validated metrics (Accuracy, Recall, F1, AUC).
  - Exports:
    - `churn_RandomForestClassifier.pkl`
    - `churn_RandomForestClassifier_columns.pkl`
    - `RandomForestClassifier_metrics.csv`
    - `confusion_matrix_RandomForestClassifier.json`
    - `RandomForestClassifier_importances.csv` (feature importance ranking).

- `churn_MLP.ipynb`  
  Training of a **Neural Network (MLP classifier)**:
  - Pipeline = preprocessing (`OneHotEncoder` + `StandardScaler`) + `MLPClassifier`.
  - Hyperparameters tuned: hidden layer sizes, activation, regularization (`alpha`), learning rate.
  - Exports:
    - `churn_MLPClassifier.pkl`
    - `churn_MLPClassifier_preprocessor.pkl`
    - `MLPClassifier_metrics.csv`
    - `confusion_matrix_MLPClassifier.json`

---

## 🔍 How predictions are interpreted

All three models are **probabilistic classifiers**:

- For each input customer, they output **P(churn)** and **P(no churn)**.
- In the main Dash app:
  - These probabilities are shown in the **Predict** tab as progress bars.
  - The label **CHURN / NO CHURN** is obtained by comparing `P(churn)` with a 0.5 threshold.
- For the Decision Tree and Random Forest, the probability corresponds to the **class purity of the leaf** where the instance ends up (fraction of churners in that leaf).
