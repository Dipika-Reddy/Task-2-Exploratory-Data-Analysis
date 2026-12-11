\# Task 2 - Exploratory Data Analysis (EDA)



\## AI \& ML Internship - Elevate Labs



\*\*Author:\*\* R. Dipika Reddy



!\[Python](https://img.shields.io/badge/Python-3776AB?style=flat\&logo=python\&logoColor=white)

!\[Pandas](https://img.shields.io/badge/Pandas-150458?style=flat\&logo=pandas\&logoColor=white)

!\[NumPy](https://img.shields.io/badge/NumPy-013243?style=flat\&logo=numpy\&logoColor=white)

!\[Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat\&logo=jupyter\&logoColor=white)

!\[Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=flat\&logo=plotly\&logoColor=white)



\---



\## Objective



To understand the Titanic dataset using descriptive statistics and data visualization, identify patterns, trends, anomalies and relationships between passenger characteristics and survival outcomes.



\---



\## Dataset



\*\*Source:\*\* \[Titanic Dataset - Kaggle](https://www.kaggle.com/datasets/yasserh/titanic-dataset)



\- \*\*Total records:\*\* 891

\- \*\*Total columns:\*\* 12

\- \*\*Target variable:\*\* Survived

\- \*\*Dataset format:\*\* CSV



The original dataset is preserved throughout the analysis to retain its distributions, missing values and potential anomalies.



\---



\## Tools and Technologies



| Tool | Purpose |

|---|---|

| Python | Programming language |

| Jupyter Notebook | Development and analysis environment |

| Pandas | Data manipulation and statistical analysis |

| NumPy | Numerical computations |

| Matplotlib | Static data visualization |

| Seaborn | Statistical data visualization |

| Plotly | Interactive data visualization |



\---



\## Project Structure



```text

Task-2-Exploratory-Data-Analysis/

|

|-- dataset/

|   |-- Titanic-Dataset.csv

|

|-- screenshots/

|   |-- 18 static visualizations

|   |-- 2 interactive HTML visualizations

|

|-- EDA.ipynb

|-- README.md

|-- requirements.txt

|-- .gitignore

```



\---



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



\---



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



\### Major Observations



\- Female passengers had a significantly higher survival rate than male passengers.

\- First-class passengers had the highest survival rate.

\- Third-class passengers had the lowest survival rate.

\- Cabin contains approximately 77.10% missing values.

\- Age contains approximately 19.87% missing values.

\- Fare exhibits strong positive skewness and several potential outliers.

\- Passengers travelling in small family groups generally had higher survival rates.

\- Gender and passenger class show important associations with survival.

\- No feature pairs exceeded the selected absolute correlation threshold of 0.7.



\---



\## Visualizations



\### 1. Missing Value Analysis



!\[Missing Values](screenshots/missing\_values.png)



\### 2. Missing Value Heatmap



!\[Missing Value Heatmap](screenshots/missing\_value\_heatmap.png)



\### 3. Numerical Feature Distributions



!\[Histograms](screenshots/numerical\_histograms.png)



\### 4. Boxplot Analysis



!\[Boxplots](screenshots/numerical\_boxplots.png)



\### 5. Skewness Analysis



!\[Skewness](screenshots/skewness\_analysis.png)



\### 6. Categorical Feature Distributions



!\[Categorical Features](screenshots/categorical\_distributions.png)



\### 7. Survival Distribution



!\[Survival Distribution](screenshots/survival\_distribution.png)



\### 8. Survival by Gender



!\[Gender Analysis](screenshots/survival\_by\_gender.png)



\### 9. Survival by Passenger Class



!\[Class Analysis](screenshots/survival\_by\_class.png)



\### 10. Survival by Age



!\[Age Analysis](screenshots/survival\_by\_age.png)



\### 11. Survival by Age Group



!\[Age Group Analysis](screenshots/survival\_by\_age\_group.png)



\### 12. Survival by Fare



!\[Fare Analysis](screenshots/survival\_by\_fare.png)



\### 13. Survival by Embarkation Port



!\[Embarkation Analysis](screenshots/survival\_by\_embarked.png)



\### 14. Family Size Analysis



!\[Family Size](screenshots/family\_size\_survival.png)



\### 15. Gender and Passenger Class



!\[Gender and Class](screenshots/gender\_class\_survival.png)



\### 16. Pairplot Analysis



!\[Pairplot](screenshots/pairplot\_analysis.png)



\### 17. Correlation Heatmap



!\[Correlation Heatmap](screenshots/correlation\_heatmap.png)



\### 18. Feature Correlation with Survival



!\[Survival Correlation](screenshots/survival\_correlation.png)



\---



\## Interactive Visualizations



Interactive visualizations were created using Plotly to provide additional insights through hovering, zooming and filtering.



| Visualization | File |

|---|---|

| Interactive Age vs Fare Analysis | \[View HTML File](screenshots/interactive\_age\_fare.html) |

| Interactive Survival Analysis | \[View HTML File](screenshots/interactive\_survival\_analysis.html) |



> Download the HTML files and open them in a web browser to interact with the visualizations.



\---



\## Feature-Level Inferences



| Feature | Observation | Future ML Recommendation |

|---|---|---|

| PassengerId | Unique identifier | Exclude from model training |

| Survived | Moderate class imbalance | Use stratified splitting |

| Pclass | Associated with survival | Retain as a predictive feature |

| Name | High cardinality | Consider extracting titles |

| Sex | Strong association with survival | Encode and retain |

| Age | Missing values and outliers | Apply suitable imputation |

| SibSp | Positively skewed | Consider family-based features |

| Parch | Positively skewed | Consider family-based features |

| Ticket | High cardinality | Investigate ticket grouping |

| Fare | Highly skewed | Consider transformation or scaling |

| Cabin | High percentage of missing values | Consider dropping or extracting deck information |

| Embarked | Few missing values | Impute and encode |

| FamilySize | Survival varies across family sizes | Consider as a derived feature |



\---



\## How to Run



\### 1. Clone the repository



```bash

git clone https://github.com/Dipika-Reddy/Task-2-Exploratory-Data-Analysis.git

```



\### 2. Navigate to the project directory



```bash

cd Task-2-Exploratory-Data-Analysis

```



\### 3. Install the required dependencies



```bash

pip install -r requirements.txt

```



\### 4. Launch Jupyter Notebook



```bash

jupyter notebook

```



\### 5. Execute the notebook



\- Open `EDA.ipynb`.

\- Restart the kernel and run all cells.

\- Explore the generated statistical results and visualizations.



\---



\## Learning Outcomes



\- Descriptive statistical analysis.

\- Understanding numerical and categorical data distributions.

\- Missing value and anomaly identification.

\- Skewness and outlier analysis.

\- Univariate, bivariate and multivariate analysis.

\- Correlation and multicollinearity analysis.

\- Interactive data visualization using Plotly.

\- Pattern recognition and feature-level interpretation.



\---



\## Conclusion



Exploratory Data Analysis was successfully performed on the Titanic dataset using statistical techniques and data visualization.



The analysis identified meaningful patterns and relationships associated with passenger survival, particularly gender, passenger class, fare and family size.



The original dataset was preserved to retain its characteristics. The findings provide a foundation for future data preprocessing, feature engineering and machine learning applications.



The identified relationships represent statistical associations and do not establish causation.



\---



\## Author



\*\*R. Dipika Reddy\*\*



AI \& ML Intern - Elevate Labs



\*\*GitHub:\*\* \[Dipika-Reddy](https://github.com/Dipika-Reddy)

