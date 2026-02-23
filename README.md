📊 Simple Sales Data Analysis with SQL and Python

This project demonstrates how to use Python alongside a local SQLite database to perform basic data analysis and visualization. It pulls simple sales metrics (total quantity sold and total revenue) using SQL queries, loads the data into pandas, and generates a bar chart using matplotlib.

🛠 Tools & Technologies Used
Python: The core programming language.

SQLite (sqlite3): Built-in Python library for lightweight, file-based database management (no server setup required).

Pandas: Used for data manipulation and converting SQL query results into an easy-to-read DataFrame.

Matplotlib: Used for data visualization to create a basic bar chart.

📂 Project Structure
sales_analysis.py (or .ipynb): The main script that creates the database, runs the SQL query, and plots the data.

sales_data.db: The SQLite database file containing the sales table (generated automatically by the script).

screenshot.png: The output bar chart image showing revenue by product.

🚀 Getting Started
1. Prerequisites
Ensure you have Python installed on your system. You will also need to install the required external libraries. Open your terminal or command prompt and run:

Bash
pip install pandas matplotlib
(Note: sqlite3 comes pre-installed with standard Python distributions).

2. Running the Code
If you are using a Python script:
Run the script from your terminal:

Bash
python sales_analysis.py
If you are using a Jupyter Notebook:

Open the .ipynb file in your Jupyter environment.

Run the cells sequentially.

🔍 How It Works
Database Creation & Seeding: The script connects to (or creates) sales_data.db and populates a single sales table with mock data (product name, quantity, and price).

SQL Query Execution: It runs a SQL SELECT statement to group the sales by product, calculating the SUM(quantity) and the total revenue (SUM(quantity * price)).

Data Processing: The SQL output is loaded directly into a pandas DataFrame for easy handling.

Display & Visualization: The script prints the tabular results to the console and generates a bar chart plotting Product vs. Revenue, which is then saved locally as screenshot.png.
