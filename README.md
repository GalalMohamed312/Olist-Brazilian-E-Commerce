Brazilian E-Commerce Data Analysis (Olist Dataset)

This project presents a full-cycle analysis of the Brazilian E-Commerce Public Dataset by Olist, sourced from Kaggle.
The analysis includes data cleaning, preprocessing, exploratory data analysis (EDA), segmentation, visualization, and business insights delivered through reports and interactive dashboards.


📁 Dataset Description

Dataset: Brazilian E-Commerce Public Dataset by Olist
Source: Kaggle
The dataset contains multiple tables, including:

Orders

Order Items

Customers

Payments

Products

Sellers

Reviews

Geolocation

This multi-table schema allows complex analysis of the full e-commerce lifecycle.

🎯 Project Objectives

Clean and preprocess customer, product, sales, and review data

Perform Exploratory Data Analysis (EDA)

Understand customer satisfaction through review segmentation

Analyze sales trends, geographic distribution, and payment behavior

Build KPIs and visual dashboards

Generate actionable business insights from the data

🔧 Technologies Used

Python → Pandas, NumPy, Matplotlib, Seaborn

Power BI → Data modeling, DAX, and visualization

SQL → Extracting and structuring data

GitHub → Project documentation and version control

📊 Key Insights
1. Overall Summary

Total Sales: 16M

Orders: 99K

Customers: 99K

Products: 33K

2. Review Insights

Review score increased year over year

Average review score: 81%

70% of reviews were 5-star

Most products received consistently high ratings

3. Sales Insights

Top State: São Paulo (SP)

Top City: São Paulo

Strong regional demand concentration in urban locations

4. Payment Insights

79% of payments were made using credit cards

Customers prefer secure and flexible payment options

🔍 Analysis Workflow
1. Data Cleaning & Preparation

Removed duplicates

Handled missing values

Standardized column formats

Merged multi-table schema into a star-model structure

2. Exploratory Data Analysis (EDA)

Sales trends

Order frequency

Product demand

Customer behavior patterns

Review score distribution and yearly trend

3. Segmentation

Review score segmentation (1–5)

Customer segmentation based on behavior

Product category segmentation

4. Visualization

Built interactive dashboards in Power BI

KPI cards for sales, orders, products, and reviews

Maps for geographic performance

Trend charts and distribution graphs

5. Business Insights

Identified top-selling regions and products

Revealed customer satisfaction patterns

Evaluated payment method performance

Provided insights for marketing and operational improvements

📁 Project Structure
📦 Olist-Ecommerce-Analysis
│
├── data/                   # Raw and cleaned datasets
├── notebooks/              # Jupyter notebooks for EDA
├── powerbi-dashboard/      # PBIX dashboard file
├── visuals/                # Exported charts and figures
├── src/                    # Python scripts (cleaning, modeling, etc.)
└── README.md               # Project documentation

📄 Deliverables

✔ Cleaned dataset

✔ Python EDA notebook

✔ Segmentation and analysis scripts

✔ Power BI interactive dashboard

✔ Business insights summary

🚀 Future Improvements

Build predictive models (sales forecasting, churn prediction)

Add RFM customer segmentation

Deploy dashboard using Power BI Service or Streamlit

Add more advanced NLP on review comments

🙌 Acknowledgments

Dataset provided by Olist
Available on Kaggle: “Brazilian E-Commerce Public Dataset by Olist”.
