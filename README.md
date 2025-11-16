🚀 Customer Purchase Behavior & Sentiment Analysis

A complete end-to-end analytics project combining SQL, Python, and Power BI to analyze customer purchase patterns and sentiment insights.

🖼️ Dashboard Preview
<div align="center"> <img src="https://github.com/usha-bharadwaj/-E-commerce-Return-Rate-Reduction-Analysis/blob/main/Screenshot%202025-11-16%20113719.png?raw=true" height="300" /> </div>
📌 1️⃣ Project Overview
🎯 Objective

To analyze:

Customer purchase patterns

Product performance

Customer sentiment from reviews

Trends for business decision-making
_______________________________________________________________________________________________

📂 2️⃣ Datasets Used
📘 A. Customer Purchase Dataset
Fields:
- Transaction ID
- Customer ID
- Customer Name
- Product ID
- Product Name
- Product Category
- Quantity
- Price
- Purchase Date
- Country
_______________________________________________________________________________________________

📙 B. Customer Review Dataset
Fields:
- Review ID
- Customer ID
- Product ID
- Review Text
- Review Date
_______________________________________________________________________________________________

⚙️ 3️⃣ Key Components
🔹 A. SQL — Data Extraction & Transformation
✔ Created MySQL database schema
✔ Imported raw datasets
✔ Cleaned and normalized tables
✔ Designed analytical queries for:
   - Revenue by customer
   - Sales by product & category
   - Time-based purchase trends
_______________________________________________________________________________________________

🔹 B. Python — Data & Sentiment Analysis
✔ Connected MySQL using pymysql
✔ Performed data cleaning & processing
✔ Sentiment analysis using TextBlob
✔ Generated insights:
   - Monthly/Yearly trends
   - Top customers
   - Best-selling categories
   - Sentiment distribution
✔ Visualizations with matplotlib & seaborn
_______________________________________________________________________________________________

🔹 C. Power BI — Visualization & Reporting
✔ Interactive dashboard
✔ Filters for category, timeframe, customer
✔ Revenue and product performance charts
✔ Sentiment breakdown by product/category
_______________________________________________________________________________________________

📦 4️⃣ Deliverables Included

📁 SQL
cust_pur_details.sql

📁 Python Notebook
Customer Purchase Behavior and Sentiment Analysis.ipynb

📁 Power BI Dashboard
Ecommerce Analytics Dashboard.pbix
Ecommerce Analytics Dashboard.pdf
_______________________________________________________________________________________________

🛠️ 5️⃣ Tools & Technologies
Database       : MySQL
Language       : Python
Libraries      : pandas, numpy, TextBlob, matplotlib, seaborn, pymysql
Visualization  : Power BI
_______________________________________________________________________________________________

🚀 6️⃣ How to Use
📌 Step 1 — Clone Repository
git clone <your-repo-link>

📌 Step 2 — Setup MySQL
Run cust_pur_details.sql

📌 Step 3 — Run Notebook
Execute: Customer Purchase Behavior and Sentiment Analysis.ipynb

📌 Step 4 — View Dashboard
Open Ecommerce Analytics Dashboard.pbix
_______________________________________________________________________________________________

📈 7️⃣ Insights You Will Get
✔ Monthly & yearly purchase trends
✔ High-value customers & patterns
✔ Best-performing products & categories
✔ Sentiment impact on product performance
✔ Combined dynamic dashboard
_______________________________________________________________________________________________

📁 8️⃣ Repository Structure
├── data/
│   ├── customer_purchase_data.csv
│   ├── customer_reviews_data.csv
│   ├── updated_reviews_data.csv
│
├── sql/
│   ├── cust_pur_details.sql
│
├── notebooks/
│   ├── Customer Purchase Behavior and Sentiment Analysis.ipynb
│
├── dashboard/
│   ├── Ecommerce Analytics Dashboard.pbix
│   ├── Ecommerce Analytics Dashboard.pdf
│
├── README.md
_______________________________________________________________________________________________

🙏 Acknowledgments

Thanks to all open-source tools including
pandas, numpy, TextBlob, matplotlib, seaborn, and others that made this project possible.
