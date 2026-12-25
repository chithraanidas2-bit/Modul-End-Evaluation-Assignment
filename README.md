# Modul-End-Evaluation-Assignment
End-to-end Power BI module end assessment covering Power Query data cleaning, regional and product visualizations, profit trend analysis, and DAX calculations (measures, calculated tables, and calculated columns).

## Dataset
- **File:** `SalesData_1000Rows_WithIssues_copy.csv`

---

## Q1: Data Cleaning & Loading
1. Loaded the CSV file into **Power Query Editor**.
2. Cleaned the data (removed duplicates and corrected data types).
3. Handled **missing values**:
   - `CustomerName` → `Unknown Customer`
   - `Product` → `Unknown`
   - `Region` → `Unknown`
4. Verified the **Date Hierarchy** (`Year`, `Quarter`, `Month`, `Day`) on `OrderDate`.
5. Clicked **Close & Apply** to load the data into Power BI.

---

## Q2: Visualizations (Report View)

### 1. Pie Chart — *Order Distribution By Region*
- **Legend:** `Region`
- **Values:** Count of `OrderID`

### 2. Clustered Column Chart — *Top 5 Trending Product By Orders*
- **X-axis:** `Product`
- **Y-axis:** Count of `OrderID`
- **Filter:** Top N → Top **5** by Count of `OrderID`

### 3. Line Chart — *Profit Trend Over Time*
- **X-axis:** `OrderDate` Hierarchy (`Year`) — *Title: Order Year*
- **Y-axis:** `Total Profit` measure — *Title: Total Profit*

---

#### Q3: DAX Calculations
### 1. Calculated Table 
East Region Orders =
FILTER(
    SalesData_1000Rows_WithIssues_copy,
    SalesData_1000Rows_WithIssues_copy[Region] = "East"
)
### 2. Calculated Measure — `Total Profit`
```dax
Total Profit = SUM('SalesData_1000Rows_WithIssues_copy'[Profi

### 3. Calculated Column
ProfitCostDifference =
SalesData_1000Rows_WithIssues_copy[Profit] - SalesData_1000Rows_WithIssues_copy[Cost]
