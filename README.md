Retail Sales Data Exploration | Foundational Data Analytics Project



This project demonstrates end-to-end data analysis and visualization using Python (Pandas) and Power BI on a sample retail sales dataset.  

It explores customer behavior, sales trends, and product performance to derive actionable business insights.







Project Overview



The Retail Sales Data Exploration project focuses on understanding key retail metrics such as:

\- Top-selling products

\- Sales trends over time

\- Customer demographics

\- Category-wise performance



The project workflow follows a complete data analytics pipeline — from data cleaning and transformation in Python to visualization in Power BI.

&nbsp;Objectives



1\. Clean and preprocess raw retail data to ensure accuracy and consistency.  

2\. Analyze sales data to identify:

&nbsp;  - Top-performing product categories  

&nbsp;  - Key customer segments  

&nbsp;  - Monthly/seasonal sales trends  

3\. Create interactive Power BI dashboards for actionable business insights.







Tools \& Technologies



| Tool / Library | Purpose |

|----------------|----------|

| Python (Pandas, NumPy) | Data cleaning, preprocessing, and analysis |

| Matplotlib / Seaborn | Exploratory data visualization |

| Power BI | Dashboard creation and business intelligence |

| Jupyter Notebook | Code development and documentation |

| GitHub | Version control and project showcase |



&nbsp;Project Structure

Retail\_Sales\_Data\_Exploration/

│

├── data/

│ ├── raw/Original Kaggle dataset

│ └── processed/ retail\_sales\_clean.csv # Cleaned dataset exported from Python

│

├── notebooks/

│ └── Retail\_Sales\_Analysis.ipynb # Jupyter Notebook with data exploration

│

├── dashboards/

│ └── Retail\_Sales\_Dashboard.pbix # Power BI Dashboard file

│

├── README.md # Project documentation 





&nbsp;Data Cleaning (Python)



Key steps performed in the Jupyter Notebook:



\- Removed missing or duplicate records  

\- Standardized date formats and string cases  

\- Handled inconsistent product category names  

\- Created new columns such as `Total\_Amount = Quantity \* Price`  

\- Verified data types and exported cleaned dataset as CSV



Example snippet:



python

Load and clean dataset

import pandas as pd



df = pd.read\_csv('retail\_sales.csv')

df.drop\_duplicates(inplace=True)

df.dropna(subset=\['Customer ID', 'Product Category'], inplace=True)

df\['Date'] = pd.to\_datetime(df\['Date'])

df.to\_csv('retail\_sales\_clean.csv', index=False)



**Power BI Dashboard**



The Power BI dashboard was designed to highlight key insights:



**Page 1: Sales Overview Dashboard**



KPIs: Total Sales, Total Transactions, Unique Customers



Line Chart: Sales Trend Over Time



Bar Chart: Top Product Categories



Filter (Slicer): Gender-based sales filtering



**Page 2: Customer Insights Dashboard**



Age distribution by gender



Top categories preferred by each customer group



Monthly sales patterns and repeat customer behavior





 **How to Run This Project**



&nbsp;>Run Data Cleaning Notebook



&nbsp;>Open the Jupyter Notebook and execute all cells:



&nbsp;>jupyter notebook notebooks/Retail\_Sales\_Analysis.ipynb



&nbsp;>Export Cleaned Dataset



&nbsp;>The cleaned CSV file (retail\_sales\_clean.csv) will be generated in the /data/processed/ folder.



&nbsp;>Open Power BI Dashboard



&nbsp;>Open Retail\_Sales\_Dashboard.pbix → refresh data → view visuals.



&nbsp;**Key Insights**



>>Electronics and Clothing were the top-performing categories.



>>Peak sales occurred during festive and holiday seasons.



>>Female customers aged 25–34 contributed the highest sales share.



>>Consistent returning customers indicate strong brand loyalty.



 **Summary**



This project highlights:



Proficiency in Python data wrangling



Strong data visualization and storytelling using Power BI



Ability to build an end-to-end analytics solution



👩‍💻 **Author**



Priya Darshini V

📍 Aspiring Data Analyst | Python | Power BI | SQL

📧 priyadarshini2049@gmail.com

🔗 https://www.linkedin.com/in/priya-darshini-v-754a88395?utm\_source=share\&utm\_campaign=share\_via\&utm\_content=profile\&utm\_medium=ios\_app



Dataset Source: Kaggle Retail Sales Dataset



Tools: Python, Power BI, GitHub

Special thanks to open-source contributors and the data analytics community.









