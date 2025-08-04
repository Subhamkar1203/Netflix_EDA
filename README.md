

---

```
#  Netflix Data Analysis & ML Prediction Project

Welcome to the **Netflix Data Analysis & Machine Learning Prediction** project!  
This project focuses on uncovering valuable insights from Netflix's global content library using advanced data visualization and machine learning techniques. The final goal was to predict content type and drive strategic business decisions.

 **GitHub Repository**: [Netflix_EDA](https://github.com/Subhamkar1203/Netflix_EDA)

---

##  Problem Statement

Netflix needs to analyze its content catalog to understand content trends, improve recommendations, and make better acquisition decisions. This project addresses:

- Which types of content (Movie/TV Show) dominate Netflix?
- How is content distributed across years, genres, and countries?
- Can we predict content type using machine learning?
- How can business decisions be driven through data?

---

##  Dataset

- **Source**: https://drive.google.com/file/d/1xJGllnE12mAggLuRo8b0oNSshUlG8GvF/view
- **Fields**: title, director, cast, country, release_year, date_added, rating, duration, type, genre, etc.

---

##  Technologies Used

- **Languages**: Python  
- **Libraries**: Pandas, NumPy, Matplotlib, Seaborn, Plotly, Scikit-learn, XGBoost, SHAP, NLTK  
- **Model Optimization**: GridSearchCV, RandomizedSearchCV, BayesSearchCV  
- **Tools**: Jupyter Notebook, Colab

---

##  Key Features

###  Exploratory Data Analysis
- Extracted insights using **10+ types of charts** (Bar, Pie, Treemap, Line, Countplot, etc.)
- Trend analysis of content added per year  
- Top contributing countries and genres  
- Rating vs Type breakdown

###  Machine Learning
- Predictive modeling to classify Movies vs TV Shows
- Models Used: Logistic Regression, RandomForest, XGBoost
- Evaluated using: Accuracy, Precision, Recall, F1-Score
- Addressed class imbalance using **SMOTE**
- Improved performance with **hyperparameter tuning**

###  Model Explainability
- Used **SHAP values** to understand feature impact and ensure transparency

---

##  Final Outcomes

- Achieved strong model performance with RandomForest and XGBoost classifiers
- Uncovered that movies dominate the platform but TV shows are growing
- Countries like the US, India, and UK dominate content production
- Year-on-year addition of content peaked in 2019–2020
- Identified patterns that can be used by business teams for acquisition and targeting

---

##  Folder Structure

```

Netflix_EDA/
│
├── data/                 # Raw and cleaned datasets
├── charts/               # All generated visualizations
├── models/               # Saved ML models
├── notebooks/            # Jupyter notebooks for EDA & ML
├── README.md             # Project documentation
└── requirements.txt      # Python dependencies

````

---

##  Getting Started

1. Clone the repository  
```bash
git clone https://github.com/Subhamkar1203/Netflix_EDA.git
````

2. Install required packages

```bash
pip install -r requirements.txt
```

3. Open and run notebooks from the `notebooks/` folder

---

##  Business Impact

* Content team can use insights to identify growth genres and acquisition targets
* ML models can help in early classification of new titles
* Data-driven dashboards and visualizations help improve executive decision-making

---

##  Visualizations Used

We utilized various types of visualizations to enhance understanding and communication of the data, including:

* Line Charts
* Bar Plots
* Count Plots
* Treemaps
* Pie Charts
* Heatmaps
* Pair Plot
* Stacked Bar Charts


---

##  Author

**Subham Kar**
🔗 [GitHub](https://github.com/Subhamkar1203)
🔗 [LinkedIn](https://www.linkedin.com/in/subhamkar1203/)

---


```
