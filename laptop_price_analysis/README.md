# 💻 End-to-End Laptop Price Analysis Pipeline

## 📌 Project Overview
In this project, I built a full-stack data analysis pipeline to analyze the relationship between laptop hardware specifications (RAM, Storage, Brand) and Price. The goal was to transform messy, unstructured e-commerce data into actionable business insights.

## 🛠️ Tech Stack
* **Language:** Python 3.13
* **Libraries:** Pandas, NumPy, SQLAlchemy, Psycopg2
* **Database:** PostgreSQL (running in Docker Container)
* **Visualization:** Power BI Desktop
* **Infrastructure:** Docker

## 🚀 Key Features
1.  **Advanced Data Cleaning:**
    * Handled unstructured text data in 'RAM' and 'Weight' columns.
    * Engineered the 'Memory' column: Parsed complex strings (e.g., "128GB SSD + 1TB HDD") into structured quantitative features using Regex and Logic Flags.
2.  **Database Migration:**
    * Spun up a **PostgreSQL** instance using **Docker**.
    * Established an ETL (Extract, Transform, Load) pipeline to migrate cleaned data from Python to SQL.
3.  **Analysis & Insights:**
    * Executed SQL queries with Case Statements and Type Casting to categorize storage types.
    * **Insight:** Laptops with "Hybrid Storage" (SSD + HDD) are the most expensive category on average, surpassing even Pure SSD models due to their prevalence in high-end gaming machines.

## 📊 Dashboard
![Dashboard Screenshot](assets/dashboard_screenshot.png)
*The Power BI dashboard allows users to filter by Brand and Type (Gaming, Ultrabook) to visualize price correlations.*

## 💡 How to Run This
1.  Clone the repository.
2.  Run `docker run --name my_docker_postgres -e POSTGRES_PASSWORD=password123 -p 5433:5432 -d postgres`
3.  Install requirements: `pip install pandas sqlalchemy psycopg2-binary`
4.  Run the Jupyter Notebook `analysis_notebook.ipynb`.