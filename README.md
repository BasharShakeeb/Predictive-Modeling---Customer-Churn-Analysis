# Predictive Modeling - Customer Churn Analysis

##  Overview
This project focuses on building and evaluating classification models to predict customer churn. The objective is to identify customers who are likely to leave the telecommunications service based on their usage patterns and plan details, enabling proactive retention strategies.

##  Key Features
- **Data Loading & EDA**: Analysis of a dataset containing 2,666 records and 20 features (`churn-bigml-80.csv`). Explored feature distributions and determined the baseline churn rate (14.55%).
- **Data Preprocessing**: 
  - Converted categorical variables (State, International plan, Voice mail plan) into numerical formats using `LabelEncoder`.
  - Applied feature scaling via `StandardScaler` to ensure optimal performance for distance-based models.
- **Model Training**: Implementation and comparison of three distinct classification algorithms:
  - Logistic Regression
  - Decision Tree Classifier
  - Random Forest Classifier
- **Model Evaluation**: Comprehensive assessment of each model using Accuracy, Precision, Recall, and F1-Score.
- **Hyperparameter Tuning**: Optimization of the best-performing model to improve predictive accuracy.
- **Feature Importance**: Extraction and visualization of the most significant factors driving customer churn.

##  Results
The models were evaluated to determine the most reliable predictor of customer churn.

*   **Best Performing Model**: Random Forest (after hyperparameter tuning)
*   **Accuracy**: 94.94%
*   **Precision**: 96.36%
*   **Recall**: 67.95%
*   **F1-Score**: 79.70%

**Top 3 Features Affecting Customer Churn:**
1. **Total day minutes**: The amount of time spent on calls during the day.
2. **Total day charge**: The total financial charge for day calls.
3. **Customer service calls**: The number of times the customer contacted support.

**Generated Visualizations:**
- `churn_distribution.png`: Details the class distribution (Churn vs. No Churn) using bar and pie charts.
- `feature_importance.png`: Visualizes the relative importance of predictive features.

##  Technologies Used
- **Python**: Core programming language for data analysis and machine learning.
- **Pandas**: Used for data manipulation, cleaning, and structuring.
- **NumPy**: Used for numerical computations.
- **Matplotlib**: Used for creating static and professional visualizations.
- **Scikit-Learn (sklearn)**: Utilized for data preprocessing (`LabelEncoder`, `StandardScaler`), model building (`LogisticRegression`, `DecisionTreeClassifier`, `RandomForestClassifier`), hyperparameter tuning, and evaluation metrics (`accuracy_score`, `precision_score`, `recall_score`, `f1_score`, `classification_report`).

##  Repository Structure
```text
task_3/
│
├── predictive.ipynb          # Jupyter Notebook containing the full modeling pipeline
├── churn_distribution.png    # Visualization of the customer churn distribution
├── feature_importance.png    # Visualization of the most important predictive features
└── README.md                 # Project documentation (this file)
```

##  How to Run
1. Ensure you have Python installed along with the essential data science libraries (`pandas`, `numpy`, `matplotlib`, `scikit-learn`).
2. Clone this repository to your local machine.
3. Open `predictive.ipynb` using Jupyter Notebook, JupyterLab, or any compatible IDE (e.g., VS Code).
4. **Important**: Verify that the dataset path `../churn prdiction data/churn-bigml-80.csv` is correctly mapped relative to your notebook's execution directory.
5. Run the cells sequentially to execute the data preprocessing, model training, evaluation, and chart generation steps.
