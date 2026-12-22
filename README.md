# NumPy & Pandas Real-Data Analysis

A beginner-friendly **Data Science / EDA project** using the Titanic passenger dataset.

This repository follows the learning flow I have completed so far: **Python → NumPy → Pandas → Real-Data Analysis → EDA → Visualization**.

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

Correlation is used to measure the strength and direction of a relationship between numerical variables.

### 7. Visualization with Matplotlib

#### Bar chart
Used to compare categories.

Example:
```python
survival_rate = df.groupby("pclass")["survived"].mean() * 100

plt.bar(survival_rate.index, survival_rate.values)
```

#### Scatter plot
Used to visualize the relationship between two numerical variables.

Example:
```python
plt.scatter(df["age"], df["fare"])
```

#### Histogram
Used to understand the distribution of one numerical variable.

Example:
```python
plt.hist(df["age"])
```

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
- additional Titanic-related columns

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

## Important findings

Some findings from the analysis:

- Overall survival rate is about **38.4%**.
- First-class passengers had the highest survival rate, about **63%**.
- Second-class survival was about **47%**.
- Third-class survival was about **24%**.
- Female survival was much higher than male survival.
- `pclass` has a moderate negative correlation with survival because a larger class number represents a lower passenger class.
- `fare` has a weak positive correlation with survival.
- `age` and `fare` have a very weak positive correlation.
- `family_size` and `fare` have a weak positive correlation.

Correlation does **not** prove causation; it only describes the strength and direction of a numerical relationship.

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

**Completed:** NumPy → Pandas → basic data cleaning → feature engineering → grouping → correlation → basic EDA → Matplotlib visualization.

**Next:** Box plots and deeper EDA, followed by statistics, regression, machine learning, and eventually a capstone project.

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
