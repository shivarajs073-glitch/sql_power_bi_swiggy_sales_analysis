# sql_power_bi_swiggy_sales_analysis


# Swiggy Sales Analysis & Business Requirements

## 1. Data Cleaning & Validation in SQL

The raw table `swiggy_data` contains food delivery records across Bangalore, restaurants, categories, and dishes.

The first goal is to ensure data quality by performing:

### Null Check
Identify missing values in:
- `State`
- `City`
- `Order_Date`
- `Restaurant_Name`
- `Location`
- `Category`
- `Dish_Name`
- `Price`
- `Rating`
- `Rating_Count`

### Blank/Empty String Check
Detect fields containing blank values that may cause inaccurate analysis.

### Duplicate Detection
Find duplicate rows using grouping on all business-critical columns.

### Duplicate Removal
Use `ROW_NUMBER()` to delete surplus duplicate rows while retaining one clean copy for each unique order.

## 2. Dimension and Fact Tables

Create the following tables:

| Table | Fields / Purpose |
| --- | --- |
| `dim_date` | Year, Month, Quarter, Week |
| `dim_location` | State, City, Location |
| `dim_restaurant` | Restaurant_Name |
| `dim_category` | Cuisine/Category |
| `dim_dish` | Dish_Name |
| `fact_swiggy_data` | Price, Rating, Rating_Count, and foreign keys to all dimensions |

Populate each dimension with **distinct** data from the cleaned source, load the fact table with all keys resolved, and create a **star schema** in Power BI modeling.

## 3. 🔍 KPI Development

Once the schema is built, compute the core performance indicators:
- Total Orders
- Total Revenue (INR Million)
- Average Dish Price
- Average Rating

## 4. Date-Based Analysis
- Monthly order trends

## 5. Location-Based Analysis
- Top 10 locations by order volume

## 6. Food Performance
- Top 10 restaurants by orders
- Most ordered dishes
- Cuisine performance: Orders + Average Rating

## 7. Customer Spending Pattern

Analyze the distribution of orders across these spending buckets:
- Under ₹100
- ₹100–199
- ₹200–299
- ₹300–499
- ₹500+

## 8. 💡 Business Insights
- February sales are high, while March sales are low. Sales in the remaining months are almost the same.
- Customers in Rajarajeshwari Nagar and Whitefield place more orders, whereas Bidadi and Jalahalli have the lowest order volumes.
- Choco Lava Cake is the most ordered dish.
- Items priced up to ₹300 are ordered more frequently.

## 9.  🚀 Conclusion & Recommendations
- Swiggy should introduce more offers and run more advertisements during March to improve order volumes.
- Swiggy should target more **Pizza** and **Cake** outlets in Bidadi and Jalahalli, focusing on items priced under ₹300 to improve orders in these locations.


![Project Screenshot](https://github.com/shivarajs073-glitch/sql_power_bi_swiggy_sales_analysis/blob/main/Dashboard.png)
