# ChurnApp Models
## 🧠 Model training

All models are **binary classifiers** that predict whether a customer will **churn (`Yes`) or not churn (`No`)**.  
Training is done **offline** in the Jupyter notebooks included in this repo:

- `churn_EDA.ipynb` – Loads the Telco Customer Churn dataset, cleans basic issues
  (`TotalCharges` as numeric, `Churn` mapped to 0/1) and explores the main patterns
  that later guide the choice of features and models.

### 🌳 Decision Tree (CART)

Notebook: `churn_CART.ipynb`

- Model: `sklearn.tree.DecisionTreeClassifier` trained on the cleaned dataset.
- The tree is **regularised and pruned** to avoid overfitting:
  - First a full tree is fitted and the **cost-complexity pruning path** is computed.
  - Using `ccp_alpha` values from this path, several pruned trees are evaluated.
  - The final `ccp_alpha` (and depth / min samples per leaf) is chosen as a compromise
    between **simplicity** (shallower tree, fewer leaves) and **validation performance**.
- Metrics (Accuracy, Precision, Recall, F1, AUC) and the confusion matrix are saved as
  CSV/JSON in `models/DecisionTreeClassifier_*.{csv,json}`.
- In the app, the **churn probability** is the **class proportion in the leaf**
  where the customer ends up (leaf purity).  
  - Example: if 80% of training samples in that leaf were churners → `P(churn) = 0.8`.

### 🌲 Random Forest

Notebook: `churn_ensembles_RandomForest.ipynb`

- Model: `sklearn.ensemble.RandomForestClassifier` trained on the same feature set.
- Key hyperparameters tuned/checked:
  - `n_estimators` (number of trees),
  - `max_depth` / `min_samples_leaf` (to control overfitting),
  - `max_features` (features considered at each split),
  - `class_weight` (to reduce imbalance between churn / no churn if needed).
- The forest aggregates predictions by **averaging the probabilities** of all trees
  and predicting the class with the highest probability.
- Evaluation metrics, confusion matrix and **feature importances** are exported to the
  `models/` folder.

### 🧠 Neural Network (MLP)

Notebook: `churn_MLP.ipynb`

- Model: `sklearn.neural_network.MLPClassifier` wrapped in a `Pipeline`:
  - `ColumnTransformer` for preprocessing:
    - numeric features → `MinMaxScaler`,
    - categorical features → `OneHotEncoder`.
  - The transformed features feed the MLP classifier.
- The network is trained as a **probabilistic classifier**:
  - the final neuron outputs `P(churn)` via a sigmoid/softmax layer.
- Relevant hyperparameters (hidden layer sizes, activation, regularisation and
  early-stopping settings) are chosen based on validation performance, not just
  training accuracy.
- The fitted **preprocessor** and **MLP model** are saved with `joblib` in `models/`.

### 🔮 How the app uses the models

The Dash app **does not re-train** models in production. It simply:

1. Loads the serialized models and preprocessing objects from `models/`  
   (`churn_*Classifier.pkl`, `*_columns.pkl`, `churn_MLPClassifier_preprocessor.pkl`).
2. Builds a feature vector from the user input (or selected row in the dataset).
3. Asks each model for the **churn probability**:
   - Decision Tree → leaf purity,
   - Random Forest → average probability across trees,
   - MLP → neural network output.
4. In the **`/predict`** page, these probabilities are converted to:
   - a **label** (`CHURN` / `NO CHURN`, using a 0.5 threshold), and  
   - a **progress bar** that visually encodes `P(churn)` for each model card.




Tú dijiste:

me he creado un repo para subir os modelos. dame un README para este mini repo 


ChatGPT Plus

Pensó durante 13s
Perfecto, este mini-repo te ha quedado súper limpio 😍. Aquí tienes un README listo para copiar/pegar en README.md:

markdown
Copiar código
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
