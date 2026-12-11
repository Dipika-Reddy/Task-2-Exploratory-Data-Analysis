\# Task 2 - Exploratory Data Analysis (EDA)



\## AI \& ML Internship - Elevate Labs



\*\*Author:\*\* R. Dipika Reddy



\## Objective



To understand the Titanic dataset using descriptive statistics and data visualization, identify patterns, trends, anomalies and relationships between passenger characteristics and survival outcomes.



\## Dataset



\[Titanic Dataset - Kaggle](https://www.kaggle.com/datasets/yasserh/titanic-dataset)



The dataset contains 891 passenger records and 12 columns.



\## Tools and Technologies



\- Python

\- Jupyter Notebook

\- Pandas

\- NumPy

\- Matplotlib

\- Seaborn

\- Plotly



\## Implementation



1\. Dataset loading and initial exploration.

2\. Descriptive statistical analysis.

3\. Missing value and duplicate record analysis.

4\. Univariate analysis using histograms and boxplots.

5\. Skewness and outlier analysis.

6\. Categorical feature analysis.

7\. Bivariate survival analysis.

8\. Multivariate analysis.

9\. Family size feature analysis.

10\. Pairplot and correlation analysis.

11\. Multicollinearity analysis.

12\. Interactive visualization using Plotly.

13\. Pattern identification and feature-level inferences.



\## Key Findings



| Metric | Result |

|---|---:|

| Total passengers | 891 |

| Total columns | 12 |

| Survived passengers | 342 |

| Non-survived passengers | 549 |

| Overall survival rate | 38.38% |

| Female survival rate | 74.20% |

| Male survival rate | 18.89% |

| First-class survival rate | 62.96% |

| Second-class survival rate | 47.28% |

| Third-class survival rate | 24.24% |

| Missing values | 866 |

| Duplicate records | 0 |



Gender and passenger class show important associations with survival. Fare is highly positively skewed, and several numerical features contain potential outliers.



\## Visualizations



\### Missing Value Analysis



!\[Missing Values](screenshots/missing\_values.png)



\### Numerical Feature Distributions



!\[Histograms](screenshots/numerical\_histograms.png)



\### Boxplot Analysis



!\[Boxplots](screenshots/numerical\_boxplots.png)



\### Skewness Analysis



!\[Skewness](screenshots/skewness\_analysis.png)



\### Categorical Feature Distributions



!\[Categorical Features](screenshots/categorical\_distributions.png)



\### Survival Distribution



!\[Survival Distribution](screenshots/survival\_distribution.png)



\### Survival by Gender



!\[Gender Analysis](screenshots/survival\_by\_gender.png)



\### Survival by Passenger Class



!\[Class Analysis](screenshots/survival\_by\_class.png)



\### Survival by Age Group



!\[Age Analysis](screenshots/survival\_by\_age\_group.png)



\### Family Size Analysis



!\[Family Size](screenshots/family\_size\_survival.png)



\### Gender and Passenger Class



!\[Gender and Class](screenshots/gender\_class\_survival.png)



\### Pairplot Analysis



!\[Pairplot](screenshots/pairplot\_analysis.png)



\### Correlation Heatmap



!\[Correlation](screenshots/correlation\_heatmap.png)



\## Interactive Visualizations



\- \[Interactive Age vs Fare Analysis](screenshots/interactive\_age\_fare.html)

\- \[Interactive Survival Analysis](screenshots/interactive\_survival\_analysis.html)



Download the HTML files and open them in a web browser to interact with the visualizations.



\## How to Run



1\. Clone or download the repository.

2\. Install the required dependencies:



&#x20;  `pip install -r requirements.txt`



3\. Launch Jupyter Notebook:



&#x20;  `jupyter notebook`



4\. Open `EDA.ipynb`.

5\. Run all notebook cells.



\## Learning Outcomes



\- Descriptive statistical analysis.

\- Understanding data distributions.

\- Missing value and anomaly identification.

\- Univariate, bivariate and multivariate analysis.

\- Correlation and multicollinearity analysis.

\- Interactive data visualization.

\- Pattern recognition and feature-level interpretation.



\## Conclusion



Exploratory Data Analysis was successfully performed on the Titanic dataset using statistical techniques and visualizations.



The analysis identified meaningful patterns and relationships associated with passenger survival. The original dataset was preserved to retain its characteristics, and the findings provide a foundation for future preprocessing, feature engineering and machine learning applications.

