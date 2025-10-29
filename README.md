# **Diamonds Classification — Model Comparison using Decision Tree, Random Forest, and XGBoost**

## **Project Overview**
This project aims to **compare the performance of three powerful machine learning algorithms — `Decision Tree`, `Random Forest`, and `XGBoost` ** on the **Diamonds dataset**.  
The main objective is to predict the **diamond quality** and evaluate how effectively each model performs using different evaluation metrics.

---

## **Objectives**
- Perform `data cleaning and preprocessing`.  
- Apply `encoding techniques` for categorical variables.  
- Train and test `Decision Tree`, `Random Forest`, and `XGBoost` classifiers.  
- Evaluate performance using `Accuracy, Precision, Recall, and F1-Score`.  
- Compare and analyze the results of all three models.  

---

## **Dataset**

The dataset is obtained directly from the **Seaborn** library.
```python
import seaborn as sns
df = sns.load_dataset('diamonds')
```



## **Technologies Used**

- Python 3.x
- Pandas, NumPy — Data manipulation and analysis
- Matplotlib, Seaborn — Data visualization
- Scikit-learn — Machine Learning models and metrics
- RandomForest - Advanced Bagging algorithm
- XGBoost — Advanced gradient boosting algorithm

## **Model Performance Summary**

|   Model         |	Accuracy  |	Precision  | Recall  |	F1 Score
|-----------------|-----------|------------|---------|-----------|
| Decision Tree   |	0.7164   | 0.7188      | 0.7217 | 0.7202     |
| Random Forest   |	0.7854   | 0.7959      | 0.7740 | 0.7822     |
| XGBoost	      | 0.8017   | 0.8138      | 0.7904 | 0.8002     |


## **Requirements**

To run this notebook, install dependencies using:

pip install -r requirements.txt


## **Contact Information**
Click on link below to contact/follow/correct me:

**Author: Khazar Shahid**

- [Email](khazarshahid2003@gmail.com)
- [Linkedin](https://www.linkedin.com/in/khazar-shahid-a9241b318/)
- [Github](https://github.com/khazarShahid)
- [Kaggle](https://www.kaggle.com/khazarshahid)
- [YouTube](https://www.youtube.com/@ITwithKS)
