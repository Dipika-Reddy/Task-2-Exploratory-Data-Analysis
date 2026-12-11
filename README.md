Task 2 - Exploratory Data Analysis (EDA)
AI & ML Internship - Elevate Labs
Author: R. Dipika Reddy

Objective
To understand the Titanic dataset using descriptive statistics and data visualization, identify patterns, trends, anomalies and relationships between passenger characteristics and survival outcomes.

Dataset
Titanic Dataset - Kaggle

The dataset contains 891 passenger records and 12 columns.

Tools and Technologies
Python

Jupyter Notebook

Pandas

NumPy

Matplotlib

Seaborn

Plotly

Implementation
Dataset loading and initial exploration.

Descriptive statistical analysis.

Missing value and duplicate record analysis.

Univariate analysis using histograms and boxplots.

Skewness and outlier analysis.

Categorical feature analysis.

Bivariate survival analysis.

Multivariate analysis.

Family size feature analysis.

Pairplot and correlation analysis.

Multicollinearity analysis.

Interactive visualization using Plotly.

Pattern identification and feature-level inferences.

Key Findings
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

Visualizations
Missing Value Analysis
Missing Values

Numerical Feature Distributions
Histograms

Boxplot Analysis
Boxplots

Skewness Analysis
Skewness

Categorical Feature Distributions
Categorical Features

Survival Distribution
Survival Distribution

Survival by Gender
Gender Analysis

Survival by Passenger Class
Class Analysis

Survival by Age Group
Age Analysis

Family Size Analysis
Family Size

Gender and Passenger Class
Gender and Class

Pairplot Analysis
Pairplot

Correlation Heatmap
Correlation

Interactive Visualizations
Interactive Age vs Fare Analysis

Interactive Survival Analysis

Download the HTML files and open them in a web browser to interact with the visualizations.

How to Run
Clone or download the repository.

Install the required dependencies:

pip install -r requirements.txt

Launch Jupyter Notebook:
jupyter notebook

Open EDA.ipynb.

Run all notebook cells.

Learning Outcomes
Descriptive statistical analysis.

Understanding data distributions.

Missing value and anomaly identification.

Univariate, bivariate and multivariate analysis.

Correlation and multicollinearity analysis.

Interactive data visualization.

Pattern recognition and feature-level interpretation.

Conclusion
Exploratory Data Analysis was successfully performed on the Titanic dataset using statistical techniques and visualizations.

The analysis identified meaningful patterns and relationships associated with passenger survival. The original dataset was preserved to retain its characteristics, and the findings provide a foundation for future preprocessing, feature engineering and machine learning applications.
