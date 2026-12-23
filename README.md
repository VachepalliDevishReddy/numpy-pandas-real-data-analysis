# NumPy & Pandas Real-Data Analysis

A beginner-friendly **Data Science / EDA project** using the Titanic passenger dataset.

This repository documents a hands-on learning path: **Python → NumPy → Pandas → Data Cleaning → Feature Engineering → EDA → Visualization → Statistics → Regression**.

## Learning flow

### 1. NumPy fundamentals
- Create NumPy arrays
- Calculate sum, mean and maximum
- Boolean filtering
- Work with 1D and 2D arrays
- Indexing and shape

### 2. Pandas fundamentals
- Load CSV data
- Understand rows and columns
- Select one or multiple columns
- Filter rows
- Use `head()`, `shape`, `columns`, `dtypes`, `describe()`
- Calculate mean, maximum, median and standard deviation
- Count categories with `value_counts()`
- Add calculated columns

### 3. Data cleaning
- Detect missing values with `isnull().sum()`
- Inspect missing rows
- Fill numerical missing values with the mean
- Fill categorical missing values with the mode

### 4. Filtering and grouping
- Single-condition filtering
- Multiple conditions with `&`
- `groupby()`
- `mean()`
- Compare survival by passenger class and sex
- Combine filtering + grouping + calculation

### 5. Feature engineering
Created:
```python
df["family_size"] = df["sibsp"] + df["parch"] + 1
```

This creates a new feature representing the passenger's family size.

### 6. Correlation
Learned:
```python
df["age"].corr(df["fare"])
df["family_size"].corr(df["fare"])
df.corr(numeric_only=True)
```

Correlation measures the strength and direction of a linear relationship between numerical variables.

### 7. Visualization with Matplotlib

#### Bar chart
Used to compare categories.

```python
survival_rate = df.groupby("pclass")["survived"].mean() * 100
plt.bar(survival_rate.index, survival_rate.values)
```

#### Scatter plot
Used to visualize the relationship between two numerical variables.

```python
plt.scatter(df["age"], df["fare"])
```

#### Histogram
Used to understand the distribution of one numerical variable.

```python
plt.hist(df["age"])
plt.hist(df["fare"])
```

#### Box plot
Used to compare distributions and identify the median, spread and potential outliers.

```python
plt.boxplot(df["fare"])
```

### 8. Statistics
Covered:
- Mean
- Median
- Mode
- Range
- Variance
- Standard deviation
- Percentiles
- Interpreting `describe()`
- Population vs sample
- Parameter vs statistic

Examples:
```python
df["age"].mean()
df["age"].median()
df["age"].mode()[0]
df["age"].std()
df["age"].quantile(0.75)
df["age"].var()
```

### 9. Hypothesis testing
Learned the basic concepts of:
- Null hypothesis (H₀)
- Alternative hypothesis (H₁)
- Significance level
- p-value
- Rejecting vs not rejecting H₀
- t-test for comparing the means of two groups

A common significance level is 0.05:
- p-value < 0.05 → reject H₀
- p-value ≥ 0.05 → do not reject H₀

### 10. Confidence intervals
Learned that a confidence interval gives a range of plausible values for a population parameter.

Common confidence levels:
- 90%
- 95%
- 99%

Higher confidence generally produces a wider interval.

### 11. Linear regression concepts
Covered:
- Independent variable (X)
- Dependent variable / target (Y)
- Regression direction
- Slope
- Intercept
- Prediction
- Residuals
- R²

Basic equation:
```
Y = mX + b
```

Residual:
```
Residual = Actual - Predicted
```

For example, when predicting age from fare:
```
X = Fare
Y = Age
Fare → Age
```

The Titanic age-fare correlation is approximately **0.10**, which is very weak. For a simple one-predictor linear regression, R² is approximately correlation², so 0.10² ≈ **0.01**. This suggests fare alone would explain only about 1% of the linear variation in age.

## Dataset

The project uses the Titanic passenger dataset. The CSV contains passenger information such as:

- `survived`
- `pclass`
- `sex`
- `age`
- `sibsp`
- `parch`
- `fare`
- `embarked`
- `family_size` created during feature engineering

The dataset contains **891 passenger records**.

## Key analysis questions

The project explores questions such as:

- What percentage of passengers survived?
- Which passenger class had the highest survival rate?
- How did survival differ by sex?
- What is the average age and fare?
- How does fare differ between passenger classes?
- How does family size relate to survival?
- Is there a relationship between age and fare?
- Is there a relationship between family size and fare?
- What does the distribution of passenger age and fare look like?
- Are there potential fare outliers?
- How do survivor and non-survivor fares differ?
- Can fare be used to predict age with linear regression?

## Important findings

Some findings from the analysis:

- Overall survival rate is about **38.4%**.
- First-class passengers had the highest survival rate, about **63%**.
- Second-class survival was about **47%**.
- Third-class survival was about **24%**.
- Female survival was much higher than male survival.
- Survivors had a higher average fare than non-survivors.
- Fare is right-skewed, with some unusually high fares.
- `pclass` has a moderate negative correlation with survival because a larger class number represents a lower passenger class.
- `fare` has a weak positive correlation with survival.
- `age` and `fare` have a very weak positive correlation.
- `family_size` and `fare` have a weak positive correlation.
- Correlation does **not** prove causation.

## Project structure

```
numpy-pandas-real-data-analysis/
├── data/
│   └── titanic.csv
├── notebooks/
│   └── analysis.ipynb
├── README.md
└── requirements.txt
```

## Libraries

- Python
- NumPy
- Pandas
- Matplotlib
- Jupyter

## Current status

**Completed:** NumPy → Pandas → data cleaning → feature engineering → grouping → correlation → EDA → Matplotlib visualization → basic statistics → hypothesis testing concepts → confidence intervals → linear regression concepts.

**Next:** Multiple linear regression and practical model building, followed by machine learning and eventually a capstone project.

## How to use

Install the dependencies:

```bash
pip install -r requirements.txt
```

Open the notebook:

```bash
jupyter notebook
```

Then open:

```
notebooks/analysis.ipynb
```

## Learning goal

This is a learning project, not just a collection of copied code. Each section represents a concept learned and practiced on real data so that the analysis can later be explained confidently in a Data Science internship interview.
