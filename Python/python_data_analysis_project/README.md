# Zomato Data Analysis Project
## Exploratory Data Analysis using Python

## 1. Project Overview

This project explores a Zomato restaurant dataset using Python. The analysis focuses on restaurant categories, customer votes, ratings, online ordering, table booking, and approximate cost for two people.

Pandas is used for data preparation and analysis, while Matplotlib and Seaborn are used to create visualizations and identify patterns.

## 2. Project Objectives

- Understand the dataset structure and summary statistics.
- Clean and prepare restaurant rating data.
- Standardize column names.
- Check for missing values and duplicate records.
- Analyze customer votes across restaurant categories.
- Compare average ratings and approximate costs.
- Explore the relationship between ratings and customer votes.
- Analyze online ordering and table booking availability.
- Visualize findings using charts and a heatmap.

## 3. Tools and Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

## 4. Dataset Overview

The dataset contains **148 rows and 7 columns**.

| Column | Description |
|---|---|
| Restaurant Name | Name of the restaurant |
| Online_Order | Online ordering availability |
| Book_Table | Table booking availability |
| Rate | Restaurant rating out of 5 |
| Votes | Number of customer votes |
| Approx_Cost(For Two People) | Approximate cost for two people |
| Listed_In(Type) | Restaurant category |

## 5. Data Cleaning

The following data preparation steps were performed:

- Converted restaurant ratings from text format (e.g., `4.1/5`) into numeric values.
- Converted column names to lowercase.
- Renamed the approximate cost column to `approx_cost`.
- Checked for missing values.
- Checked for duplicate records.

**Data quality results:**
- Total records: 148
- Total columns: 7
- Missing values: 0
- Duplicate rows: 0

## 6. Exploratory Data Analysis

The project addresses the following ten business questions:

1. How many customer votes has each restaurant type received?
2. How many restaurants offer table booking?
3. Which five restaurant records have the highest number of votes?
4. Is there a relationship between restaurant ratings and customer votes?
5. What is the average rating for each restaurant type?
6. Which restaurant type is most common in the dataset?
7. What ratings do restaurants most commonly receive?
8. Which restaurant type has the highest average cost for two people?
9. Do restaurants offering online ordering have higher ratings?
10. Which restaurant types have more records without online ordering?

## 7. Key Insights

1. **Most common restaurant type:** Dining accounts for 110 records (74.3%) out of 148.
2. **Customer votes:** Dining received the highest total votes, with 20,363.
3. **Table booking:** Only 8 records (5.4%) offer table booking, while 140 (94.6%) do not.
4. **Highest votes:** Empire Restaurant leads with 4,884 votes, followed by Meghana Foods with 4,401 votes.
5. **Rating and votes:** Restaurant ratings and customer votes show a moderate positive correlation of approximately 0.49.
6. **Highest average rating:** The other category has the highest average rating of approximately 3.91.
7. **Rating distribution:** The overall mean rating is 3.63, median is 3.7, and mode is 3.8.
8. **Highest average cost:** Buffet restaurants have the highest average approximate cost for two people, at 671.43.
9. **Online ordering:** Records offering online ordering have a higher average rating (3.86) than records without online ordering (3.49).
10. **Online ordering by category:** Dining has the highest number of records without online ordering, with 77 records.

## 8. Visualizations

The following visualizations were created as part of the analysis:

- Pie chart – Table booking availability.
- Bar chart – Top five restaurants by customer votes.
- Scatter plot – Restaurant ratings versus customer votes.
- Count plot – Restaurant category distribution.
- Histogram – Restaurant rating distribution.
- Box plot – Ratings based on online ordering availability.
- Heatmap – Restaurant category versus online ordering availability.

## 9. Conclusion

The analysis shows that Dining is the largest restaurant category and has the highest total customer votes. Buffet restaurants have the highest average approximate cost for two people, while the other category has the highest average rating.

Table booking is uncommon in the supplied dataset. Restaurants offering online ordering have higher average ratings than those without online ordering. However, this is an observed association and does not establish that online ordering causes higher ratings.

These findings describe the 148 supplied restaurant records and should not be generalized to all Zomato restaurants.

## 10. Skills Demonstrated

- Data loading and inspection using Pandas.
- Data cleaning and transformation.
- GroupBy and aggregation operations.
- Sorting and filtering data.
- Descriptive statistics.
- Correlation analysis.
- Pivot tables.
- Data visualization using Matplotlib and Seaborn.
- Exploratory Data Analysis (EDA).
- Interpreting analytical findings.

## 11. Project Files

```text
Zomato-Data-Analysis/
│
├── README.md
├── zomato_data(1).csv
└── Zomato_Exploratory_Data_Analysis.ipynb
```

## 12. How to Run the Project

1. Clone or download this repository.
2. Open the project in Jupyter Notebook.
3. Install the required libraries if they are not already installed:

```bash
pip install pandas numpy matplotlib seaborn
```

4. Keep the CSV dataset and notebook in the same directory.
5. Open `Zomato_Exploratory_Data_Analysis.ipynb`.
6. Run the notebook cells sequentially to perform the analysis and generate visualizations.
