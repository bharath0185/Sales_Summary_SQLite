# Sales Summary – SQLite Database

## Overview
This project demonstrates **basic sales data analysis** using Python and SQLite.  
The goal is to extract simple insights such as total quantity sold and total revenue per product, and visualize the results with a bar chart.

---

## Dataset
- **Database:** `sales_data.db` (SQLite)  
- **Table:** `sales`  
- **Columns:**  
  - `id` – Unique identifier for each row  
  - `product` – Product name  
  - `quantity` – Quantity sold  
  - `price` – Price per unit  

- **Sample Data:** Multiple products with quantity and price values.

---

## Tools & Technologies
- Python  
- sqlite3 (built into Python)  
- pandas  
- matplotlib  
- Jupyter Notebook (or .py file)

---

## Key Features
1. **SQL Query inside Python**  
   - Summarizes total quantity sold and total revenue per product.  

2. **Pandas DataFrame**  
   - Displays query results in a neat table.  

3. **Bar Chart Visualization**  
   - Plots total revenue for each product using matplotlib.

---

## How to Run
1. Open the Jupyter Notebook `sales_summary_task7.ipynb`.  
2. Run all cells sequentially:  
   - Step 1: Create SQLite database and insert sample data  
   - Step 2: Run SQL queries and display results  
   - Step 3: Visualize revenue as a bar chart  
3. Ensure `sales_data.db` is in the same folder as the notebook.

---

## Deliverables
- `sales_summary_task7.ipynb` – Notebook with Python + SQL queries  
- `sales_data.db` – SQLite database file  
- `sales_chart.png` (optional) – Bar chart of revenue per product  

---

## Author
**Bharath K**  