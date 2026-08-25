Data Cleaning & Visualization Project | Shahreyar Alam Page 3
3. Data Quality Issues Identified
The raw dataset was inspected for missing values, duplicates, inconsistent capitalization, invalid
quantities, invalid customer ratings, and numeric values stored as text.
Issue Example Treatment
Missing Region One region was blank Filled with the mode
Missing Quantity One quantity was blank Filled with median after validation
Missing Rating One rating was blank Filled with median
Duplicate record One complete row repeated Removed duplicate
Inconsistent Product text laptop stand vs Laptop Stand Standardized to title case
Inconsistent Region text WEST vs West Standardized capitalization
Numeric text Unit_Price stored as '550 ' Converted to numeric
Invalid Quantity Quantity = 0 Converted to missing, then imputed
Rating outlier Rating = 6.2 Treated as invalid/outlier and imputed
Before cleaning, the dataset had 41 rows. One duplicate row was removed, leaving 40 unique records
for analysis. Invalid values were corrected before calculating final sales metrics.
4. Data Cleaning Methodology
Step 1 – Load data: Read the raw dataset into a Pandas DataFrame.
Step 2 – Inspect: Check shape, data types, missing values, duplicates, and unusual values.
Step 3 – Standardize: Trim spaces and standardize text fields such as product and region names.
Step 4 – Convert data types: Convert date, price, quantity, and rating columns to appropriate
numeric/date formats.
Step 5 – Handle missing values: Use the mode for the categorical Region field and the median for
numeric Quantity and Customer_Rating.
Step 6 – Handle invalid/outlier values: Treat zero quantity as invalid and ratings outside the 1–5 scale
as invalid.
Step 7 – Remove duplicates: Remove exact duplicate records.
Step 8 – Feature engineering: Calculate Sales and extract Month from Date.
