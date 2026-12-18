# Data Science Projects

Projects completed on the Imperial College London Data Science Bootcamp (delivered by HyperionDev, 2026), written in Python with pandas, NumPy, scikit-learn, Matplotlib and seaborn.

## Projects

- **[House price prediction](Linear_Regression_Ames.ipynb)**: a multiple linear regression model that predicts house sale prices in Ames, Iowa from living area and garage size. On the test set, RMSE is about $51,300 and R² is about 0.64.
- **[Titanic survival](decision_tree_titanic_task.ipynb)**: a decision tree classifier, with tree depth tuned on a development set to balance underfitting and overfitting. It reaches 80.4% accuracy on the test set.
- **[Iris classification](iris_logistic_regression.ipynb)**: a logistic regression classifier. Accuracy, precision and recall are calculated by hand from the confusion matrix and checked against scikit-learn.
- **[Automobile data analysis](automobile_eda.ipynb)**: exploratory data analysis of car data. The notebook cleans the data, then compares price, fuel efficiency, engine size and manufacturer. The data is in `automobile.txt`.

## Running the notebooks

Install the libraries, then open any notebook in Jupyter or Google Colab:

```
pip install pandas numpy scikit-learn matplotlib seaborn
```
