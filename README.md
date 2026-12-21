# 📱 Google Play Store – Exploratory Data Analysis (EDA)

## 📌 Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) and Feature Engineering on the Google Play Store dataset using Python.

The objective is to analyse applications available on the Google Play Store, understand their characteristics, identify patterns and discover relationships between different attributes such as ratings, reviews, installations, prices, categories and app sizes.

The project involves data understanding, data cleaning, statistical analysis, data visualization and creation of meaningful new features.

---

## 🎯 Project Objectives

- Understand the structure and characteristics of the dataset.
- Identify and handle missing values and duplicate records.
- Detect inconsistent data and examine outliers.
- Perform univariate, bivariate and multivariate analysis.
- Visualize important patterns and relationships.
- Create meaningful features using feature engineering.
- Extract useful insights from the Google Play Store dataset.

---

## 📂 Dataset Description

**Dataset:** Google Play Store Dataset

The dataset contains information about mobile applications available on the Google Play Store.

### Original Dataset Information

- Number of rows: 10,841
- Number of columns: 13

### Important Attributes

| Attribute | Description |
|---|---|
| App | Name of the application |
| Category | Application category |
| Rating | User rating of the application |
| Reviews | Number of user reviews |
| Size | Application size |
| Installs | Number of installations |
| Type | Free or Paid |
| Price | Application price |
| Content Rating | Target audience rating |
| Genres | Application genre |
| Last Updated | Last update date |
| Current Ver | Current application version |
| Android Ver | Minimum Android version |

---

## 🛠️ Tools and Technologies

The following tools and Python libraries were used:

- **Python** – Programming language for data analysis.
- **Pandas** – Data manipulation and preprocessing.
- **NumPy** – Numerical operations.
- **Matplotlib** – Data visualization.
- **Seaborn** – Statistical visualization.
- **Jupyter Notebook** – Development and execution environment.
- **GitHub** – Project version control and hosting.

---

## 🔄 Project Workflow

### 1. Dataset Understanding
- Loaded the Google Play Store dataset using Pandas.
- Examined dataset dimensions and column names.
- Inspected sample records using `head()`.
- Analysed data types and descriptive statistics.

### 2. Data Cleaning and Preprocessing
- Identified missing values in different columns.
- Handled missing values using suitable statistical methods.
- Identified and removed duplicate records.
- Corrected inconsistent and malformed records.
- Converted columns into appropriate data types.
- Removed unnecessary formatting from numerical values.
- Converted application sizes into MB.
- Identified outliers using the Interquartile Range (IQR) method.
- Validated numerical values and checked data quality.

### 3. Exploratory Data Analysis (EDA)

Performed three major types of analysis:

**Univariate Analysis**
- Distribution of application ratings.
- Top 10 application categories.
- Free versus paid applications.
- Content rating distribution.
- Application size distribution.
- Application price distribution.

**Bivariate Analysis**
- Rating versus number of reviews.
- Average rating by application category.
- Average rating of free and paid applications.
- Application price versus rating.

**Multivariate Analysis**
- Correlation analysis between numerical variables.
- Relationship between application type, ratings and installations.

### 4. Data Visualization

The following visualizations were created:

- Bar charts
- Histograms
- Pie charts
- Scatter plots
- Box plots
- Correlation heatmaps

These visualizations helped identify distributions, trends, relationships and unusual values in the dataset.

---

## ⚙️ Feature Engineering

Created four additional features to improve the analytical value of the dataset.

| New Feature | Description |
|---|---|
| `App_Age_Days` | Number of days since the app's last update, calculated relative to the latest update date in the dataset. |
| `Price_Category` | Categorizes applications as Free or Paid. |
| `Size_Category` | Categorizes applications as Small, Medium, Large or Unknown. |
| `Popularity` | Categorizes applications based on their installation counts as Low, Medium or High. |

These features help make the dataset more meaningful and support further analysis.

---

## 📊 Key Findings and Observations

1. **Application Categories:** Family has the highest number of applications, followed by Game and Tools.

2. **Application Ratings:** Most applications have ratings concentrated between 4.0 and 4.5.

3. **Free and Paid Applications:** Approximately 92.61% of applications are free, while 7.39% are paid.

4. **Content Ratings:** Everyone is the most common content rating, with 8,382 applications.

5. **Average Rating:** The overall average application rating is approximately 4.20.

6. **Rating by App Type:** Paid applications have a slightly higher average rating (4.27) than free applications (4.20).

7. **Application Size:** The average application size is approximately 21.29 MB among applications with available size information.

8. **Application Price:** The average recorded application price is approximately 1.03.

9. **Data Quality:** Duplicate records and inconsistent entries were identified and handled during preprocessing.

10. **Feature Engineering:** New features were created to analyse application age, pricing, size and popularity.

---

## 📁 Repository Structure

```text
Google-Play-Store-EDA/
│
├── googleplaystore.csv
│
├── final_googleplaystore.csv
│
├── EDA_feature_engineering.ipynb
│
└── README.md
```

### File Description

- `googleplaystore.csv` – Original dataset.
- `final_googleplaystore.csv` – Cleaned dataset with additional engineered features.
- `EDA_feature_engineering.ipynb` – Jupyter Notebook containing Python code, analysis and visualizations.
- `README.md` – Project documentation.

---

## 🏁 Conclusion

This project demonstrates how Exploratory Data Analysis and Feature Engineering can be used to understand real-world datasets.

Through data cleaning, statistical analysis and visualization, meaningful patterns were identified in application categories, ratings, prices, installations and other attributes.

Feature engineering further enhanced the dataset by introducing useful attributes for analysing application age, size, pricing and popularity.

Overall, the project provided practical experience in data preprocessing, Python-based data analysis, visualization and extracting meaningful insights from data.

---

## 👩‍💻 Project Information

**Project Title:** Google Play Store Exploratory Data Analysis

**Domain:** Data Analytics

**Programming Language:** Python

**Platform:** Jupyter Notebook and GitHub
