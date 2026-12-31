\# Lead Scoring: Machine Learning Classification



\## Project Overview



This project focuses on predicting the likelihood of lead conversion using machine learning techniques. Using the X Education Lead Scoring dataset, the objective is to identify prospective customers who are more likely to convert, helping businesses prioritize their marketing and sales efforts.



\## Dataset



\- \*\*Dataset:\*\* X Education Lead Scoring

\- \*\*Observations:\*\* 9,240

\- \*\*Original Features:\*\* 37

\- \*\*Target Variable:\*\* `Converted`

\- \*\*Problem Type:\*\* Binary Classification



\## Methodology



The project follows an end-to-end machine learning workflow:



1\. Exploratory Data Analysis (EDA)

2\. Data Cleaning and Preprocessing

3\. Missing Value Analysis and Treatment

4\. Feature Selection and Engineering

5\. Categorical Feature Encoding

6\. Stratified Train/Validation/Test Splitting

7\. Random Forest Model Development

8\. Hyperparameter Optimization using RandomizedSearchCV

9\. Model Evaluation and Classification Threshold Analysis



\## Model Development



A Random Forest Classifier was developed as the primary predictive model.



Hyperparameter optimization was performed using:

\- RandomizedSearchCV

\- 5-fold cross-validation

\- 50 parameter combinations



The final model was evaluated using multiple classification metrics, with particular attention to ROC-AUC, precision, recall, and generalization performance.



\## Repository Structure



```text

lead-scoring-prediction/

├── data/

├── notebooks/

├── report/

├── results/

├── .gitignore

└── README.md

```



\## Results



The optimized Random Forest model achieved a validation ROC-AUC of \*\*0.9266\*\*.



Additional evaluation metrics and experimental findings are documented in the Jupyter Notebook and final project report.



\## Technologies Used



\- Python

\- Pandas

\- NumPy

\- Matplotlib

\- Seaborn

\- Scikit-learn

\- Jupyter Notebook



\## Project Documentation



For a detailed explanation of the methodology, experiments, analysis, and findings, refer to:



\- `notebooks/Random\_Forest\_Model.ipynb`

\- `report/Lead\_Conversion\_Analysis\_and\_Prediction.pdf`



\## Limitations and Future Improvements



\- Investigate potential temporal and target leakage in activity-related features.

\- Explore additional classification algorithms.

\- Evaluate model performance under different classification thresholds.

\- Investigate deployment possibilities for real-world lead prioritization.



\## Author



\[Ashish Ghimire]