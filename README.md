**\# 🛍️ SQL Retail Analysis \- P1**

**\#\# 📘 Project Overview**  
This project performs an \*\*exploratory and analytical study of retail sales data\*\* using \*\*PostgreSQL\*\*.    
It involves creating a retail sales table, cleaning the data, and running a series of SQL queries to uncover meaningful business insights such as top customers, best-selling months, and sales patterns across categories and time shifts.

\---

**\#\# 🧱 Table Schema**

\*\*Table Name:\*\* \`retail\_sales\`

\`\`\`sql  
CREATE TABLE retail\_sales(  
  transactions\_id INT PRIMARY KEY,  
  sale\_date DATE,  
  sale\_time TIME,  
  customer\_id INT,  
  gender VARCHAR(10),  
  age INT,  
  category VARCHAR(15),  
  quantiy INT,  
  price\_per\_unit FLOAT,  
  cogs FLOAT,  
  total\_sale FLOAT  
);

**🔍 Data Cleaning**

**✅ Checking for NULL values**

\`\`\`sql  
SELECT \* FROM retail\_sales   
WHERE   
transactions\_id IS NULL OR  
sale\_date IS NULL OR  
sale\_time IS NULL OR  
customer\_id IS NULL OR  
gender IS NULL OR  
age IS NULL OR  
category IS NULL OR  
quantiy IS NULL OR  
price\_per\_unit IS NULL OR  
cogs IS NULL OR  
total\_sale IS NULL;

**🧹 Deleting NULL records**  
\`\`\`sql  
DELETE FROM retail\_sales   
WHERE   
transactions\_id IS NULL OR  
sale\_date IS NULL OR  
sale\_time IS NULL OR  
customer\_id IS NULL OR  
gender IS NULL OR  
age IS NULL OR  
category IS NULL OR  
quantiy IS NULL OR  
price\_per\_unit IS NULL OR  
cogs IS NULL OR  
total\_sale IS NULL;

**📊 Data Exploration**

**1️⃣ Total number of sales**  
\`\`\`sql  
SELECT COUNT(\*) AS total\_sale FROM retail\_sales;

**2️⃣ Unique product categories**  
\`\`\`sql  
SELECT DISTINCT category FROM retail\_sales;

**📈 Data Analysis & Findings**

**Q1. Retrieve all sales made on 2022-11-05**  
\`\`\`sql  
SELECT \* FROM retail\_sales WHERE sale\_date='2022-11-05';

**Q2. Find transactions where category is 'Clothing', quantity \< 10, and sale month is Nov 2022**  
\`\`\`sql  
SELECT \* FROM retail\_sales   
WHERE category='Clothing'   
  AND quantiy\<10   
  AND TO\_CHAR(sale\_date,'YYYY-MM')='2022-11';

**Q3. Total sales by category**  
\`\`\`sql  
SELECT category, SUM(total\_sale) AS total\_sales   
FROM retail\_sales   
GROUP BY category;

**Q4. Average age of customers from Beauty category**  
\`\`\`sql  
SELECT AVG(age) AS average\_age\_of\_customers\_from\_beauty\_category  
FROM retail\_sales   
WHERE category='Beauty';

**Q5. Transactions where total sale \> 1000**  
\`\`\`sql  
SELECT \* FROM retail\_sales WHERE total\_sale \> 1000;

**Q6. Total number of transactions by gender and category**  
\`\`\`sql  
SELECT category, gender, COUNT(transactions\_id)   
FROM retail\_sales   
GROUP BY category, gender;

**Q7. Find best-selling month (highest average sales) in each year**  
\`\`\`sql  
SELECT \* FROM (  
  SELECT  
    EXTRACT(YEAR FROM sale\_date) AS yer,  
    EXTRACT(MONTH FROM sale\_date) AS mnth,  
    AVG(total\_sale),  
    RANK() OVER(PARTITION BY EXTRACT(YEAR FROM sale\_date) ORDER BY AVG(total\_sale) DESC) AS rnk  
  FROM retail\_sales  
  GROUP BY yer, mnth  
) AS t  
WHERE rnk=1;

**Q8. Top 5 customers by highest total sales**  
\`\`\`sql  
SELECT customer\_id, SUM(total\_sale)   
FROM retail\_sales   
GROUP BY customer\_id   
ORDER BY SUM(total\_sale) DESC   
LIMIT 5;

**Q9. Unique customers per category**  
\`\`\`sql  
SELECT category, COUNT(DISTINCT(transactions\_id))   
FROM retail\_sales   
GROUP BY category;

**Q10. Sales by time shift (Morning / Afternoon / Evening)**  
\`\`\`sql  
WITH new AS (  
  SELECT \*,  
    CASE   
      WHEN EXTRACT(HOUR FROM sale\_time) \< 12 THEN 'Morning'  
      WHEN EXTRACT(HOUR FROM sale\_time) BETWEEN 12 AND 17 THEN 'Afternoon'  
      ELSE 'Evening'  
    END AS shift  
  FROM retail\_sales  
)  
SELECT shift, COUNT(\*)   
FROM new   
GROUP BY shift;

**🧠 Insights & Observations**

1. The Clothing category contributes significant sales volume but lower average sale per transaction.  
2. The Beauty category attracts younger customers on average.  
3. Evening shifts generate more transactions compared to other time slots.  
4. The top 5 customers account for a major portion of total revenue.  
5. Certain months outperform others consistently, indicating seasonal sales trends.

**🧩 Tech Stack**

* Database: PostgreSQL  
* Tool: pgAdmin 4  
* Language: SQL

**🏁 How to Run**

1. Open pgAdmin 4 or your preferred SQL client.  
2. Create the retail\_sales table using the provided schema.  
3. Import or insert data into the table.  
4. Run the SQL queries step by step for analysis.

