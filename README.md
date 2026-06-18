# 📊 Data-Transformation-Data-Modeling
This project demonstrates end‑to‑end data preparation, transformation, cleansing, aggregation, and data modeling using Power BI and Power Query Editor.
# 📁 Dataset Overview
The project uses three CSV datasets:

List of Orders - Order ID, Order Date, Customer Name, City, State, Category, Amount, Profit

Order Details - Order ID, Category, Sub‑Category, Quantity, Amount, Profit

Sales Target - Category, Month of Order Date, Target
# 🛠️ Tasks Completed
# 1. Data Import
Imported all three CSV files into Power BI.

Opened and transformed data using Power Query Editor.

# 2. Data Transformation
Limited List of Orders to first 500 rows.

Converted:

Order Date → Date

Amount & Target → Fixed Decimal Number

Formatted Customer Name to Proper Case.

# 3. Column Creation
Created Location column:
City, State

Added Profit Margin column:
Profit / Amount

# 4. Conditional Column
Created Profit Status:

Profit < 0 → Loss

Profit = 0 → Break‑Even

Profit > 0 → Profit

# 5. Data Merging
Merged List of Orders and Order Details using Order ID.

Named the merged table Orders Data.

# 6. Data Quality Handling
Identified missing values across all tables.

Applied strategies such as:

Replacing missing values

Removing invalid records

Retaining nulls where logically required

Identified and handled duplicate rows based on business logic.

# 7. Sorting & Filtering
Sorted Orders Data by Order Date (Descending).

Applied filters to analyze orders from Tamil Nadu.

# 8. Grouping & Aggregation
Duplicated Order Details table and performed:

Count of Order ID

Average Profit by Category

Total Amount by Sub‑Category

Duplicated Sales Target table and aggregated Total Target by Month.

# 9. Data Modeling
Established relationships:

List of Orders ↔ Order Details using Order ID

Order Details ↔ Sales Target using Category

Ensured relationships are active and correctly defined.

# 📐 Data Model
The final data model includes:

Fact table: Orders Data

Dimension tables: List of Orders, Order Details, Sales Target

One‑to‑many relationships based on business keys
# 🚀 Out come
This release includes the complete Power BI solution for the E‑commerce Data Transformation & Data Modeling assignment. The project demonstrates end‑to‑end data preparation, cleansing, merging, aggregation, and relationship modeling using Power Query and Power BI Desktop.
