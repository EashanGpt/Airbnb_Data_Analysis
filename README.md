# Airbnb Data Analysis
This project performs **Exploratory Data Analysis (EDA)** on Airbnb listing data to understand pricing trends, review patterns, and factors influencing listing prices. The analysis is conducted using Python and popular data analysis libraries.

The goal of the project is to extract insights from Airbnb listing data and visualize relationships between variables such as price, reviews, accommodation capacity, city, and room type.

---

## Dataset

The dataset used in this project contains Airbnb listing information, including:

- Log Price
- Number of Reviews
- Review Scores Rating
- Accommodates (number of guests)
- Room Type
- City
- Other listing-related attributes

Price is derived from the `log_price` column using an exponential transformation.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn

---

## Project Workflow

The analysis follows these steps:

### 1. Data Loading
- Import dataset using Pandas
- Initial exploration using `head()`, `info()`, and `describe()`

### 2. Data Cleaning
- Identification of missing values
- Transformation of `log_price` into actual price

### 3. Exploratory Data Analysis

Several visualizations were created to understand the data:

#### Price Distribution
- Histogram and boxplot to analyze price spread and outliers

#### Reviews Analysis
- Distribution of the number of reviews
- Distribution of review scores

#### Feature Relationships
- Price vs number of guests accommodated
- Price vs number of reviews

#### Correlation Analysis
- Heatmap showing correlation between numerical variables

#### City-Level Analysis
- Top cities by number of listings
- Average Airbnb price by city

#### Room Type Analysis
- Comparison of price distribution across different room types

---

## Key Insights

- Airbnb prices vary significantly across cities.
- Listings accommodating more guests tend to have higher prices.
- Room type strongly influences listing price.
- Reviews and ratings provide additional signals about listing quality.

---
