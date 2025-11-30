# Decision Tree vs Random Forest: Iris Dataset

This project compares a **single Decision Tree** with a **Random Forest** classifier using the Iris dataset. It demonstrates differences in decision boundaries, accuracy, probabilities, and feature importance.

---

## Project Workflow

### 1. Data Preparation
- Loaded Iris dataset (4 features, 3 classes)
- Reduced to **2D features** (petal length & width) for visualization
- Train-test split with stratification

### 2. Model Training
- **Decision Tree:** max depth 3
- **Random Forest:** 200 trees, features per split = sqrt(#features)
- Fit both models on 2D data
- Full Random Forest trained on all features for importance analysis

### 3. Evaluation
- Accuracy comparison between single tree and RF
- Classification report for RF
- Decision region plots for 2D features
- Probability maps showing RF confidence
- Feature importance bar chart for full RF

### 4. Predictions
- Predict classes and probabilities for sample points
- Compare model confidence vs actual class

---

## Key Concepts
- Single Decision Tree vs Ensemble Random Forest
- Decision boundary visualization
- Probability maps for class predictions
- Feature importance in ensemble models
- Advantages of ensemble learning in stability and accuracy

---

## Technologies Used
- Python
- NumPy, Matplotlib
- Scikit-learn (DecisionTreeClassifier, RandomForestClassifier)
- Pandas

---

## Key Learnings
- Random Forest reduces overfitting compared to a single tree
- Visualizing decision boundaries helps understand model behavior
- Feature importance highlights influential predictors
- Probability maps show model confidence across feature space
