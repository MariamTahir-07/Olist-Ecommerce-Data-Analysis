# Olist E-Commerce Data Analysis

An end-to-end data analytics project exploring the Brazilian E-Commerce Public Dataset by Olist to uncover business insights related to sales performance, customer behavior, seller performance, delivery operations, and customer satisfaction.

The project uses Python-based data analysis and visualization techniques to transform raw e-commerce data into meaningful business insights through four interactive-style analytical dashboards.

---

## Project Overview

E-commerce businesses generate large volumes of data through customer transactions, product sales, seller activities, and delivery operations.

This project analyzes Olist's Brazilian e-commerce dataset to understand business performance, identify patterns, and highlight opportunities for improvement.

The analysis covers data cleaning, exploratory data analysis (EDA), feature engineering, statistical analysis, and dashboard development.

## Objectives

- Analyze overall sales performance and revenue trends.
- Understand customer purchasing behavior and retention.
- Evaluate seller performance and revenue contribution.
- Examine delivery performance and customer review patterns.
- Identify actionable business insights through data visualization.

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Core programming language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical computations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Jupyter Notebook | Analysis and dashboard development |
| Git & GitHub | Version control and project hosting |

## Project Workflow

1. **Data Collection:** Obtained the Brazilian E-Commerce Public Dataset by Olist.
2. **Data Cleaning:** Handled missing values, duplicates, inconsistent data types, and data quality issues.
3. **Exploratory Data Analysis:** Investigated numerical and categorical variables, distributions, relationships, and trends.
4. **Feature Engineering:** Created analytical features and datasets for sales, customers, products, sellers, and delivery performance.
5. **Statistical Analysis:** Applied statistical techniques to investigate relationships in the data.
6. **Dashboard Development:** Built four analytical dashboards using Python visualization libraries.
7. **Business Insights:** Interpreted the findings and identified potential business opportunities.

---

## Project Dashboards

### 1. Sales Performance Dashboard

Analyzes revenue trends, order volumes, product category performance, and customer payment preferences.

![Sales Performance Dashboard](visualizations/sales/sales_performance_dashboard.png)

**Key Findings:**
- Total revenue reached approximately **R$15.84 million**.
- The platform recorded **98,666 orders**.
- Average order value was approximately **R$160.58**.
- Health & Beauty generated the highest product category revenue.
- Credit cards were the most frequently used payment method.
- November 2017 recorded the highest monthly revenue and order volume.

### 2. Customer Analysis Dashboard

Explores customer purchasing frequency, spending behavior, geographical distribution, and retention patterns.

![Customer Analysis Dashboard](visualizations/customers/customer_analysis_dashboard.png)

**Key Findings:**
- The dataset contained **95,420 unique customers**.
- Only **3.05%** of customers made repeat purchases.
- Repeat customers spent an average of **R$310.49**, compared with **R$161.49** for one-time customers.
- Repeat customers had approximately **1.92 times higher average spending**.
- São Paulo recorded the highest customer count and customer revenue among the states analyzed.

### 3. Seller Performance Dashboard

Evaluates seller activity, revenue distribution, order contributions, and geographical performance.

![Seller Performance Dashboard](visualizations/sellers/seller_performance_dashboard.png)

**Key Findings:**
- The platform included **3,095 sellers**.
- Average revenue per seller was approximately **R$5,119.08**.
- Seller revenue varied considerably across the platform.
- The top 10 sellers contributed approximately **12.80% of total revenue**.
- São Paulo led in both seller count and seller revenue among the states analyzed.

### 4. Delivery & Review Analysis Dashboard

Investigates delivery duration, delivery reliability, review score distribution, and the relationship between delivery performance and customer satisfaction.

![Delivery & Review Analysis Dashboard](visualizations/delivery/delivery_review_dashboard.png)

**Key Findings:**
- Average delivery duration was approximately **12.56 days**.
- **91.89%** of delivered orders arrived on time or earlier.
- Approximately **8.11%** of delivered orders were delayed.
- Review score 5 was the most frequent rating, while score 1 also represented a notable portion of reviews.
- Orders delivered on time or earlier received higher average review scores than delayed orders, indicating an association between delivery performance and customer satisfaction.

---

## Key Business Insights

The analysis highlights several important opportunities for e-commerce businesses:

**1. Customer Retention**

The repeat purchase rate of 3.05% suggests an opportunity to improve customer retention through loyalty programs, personalized recommendations, and targeted marketing campaigns.

**2. Customer Spending**

Repeat customers demonstrated substantially higher average spending, highlighting the potential business value of encouraging repeat purchases.

**3. Seller Performance**

Revenue contribution varies across sellers, making seller-level performance monitoring important for identifying high-performing sellers and supporting underperforming ones.

**4. Delivery Experience**

Although most delivered orders arrived on time or earlier, delayed deliveries were associated with lower average review scores. Improving delivery reliability could support a better customer experience.

**5. Sales Performance**

Revenue and order trends reveal seasonal patterns and opportunities to optimize product promotions, inventory planning, and marketing strategies.

---

## Project Structure

```text
Olist-Ecommerce-Data-Analysis/
│
├── data/
│   └── processed/
│
├── Notebooks/
│   ├── Olist_Data_Analysis.ipynb
│   ├── Sales_Performance_Dashboard.ipynb
│   ├── Customer_Analysis_Dashboard.ipynb
│   ├── Seller_Performance_Dashboard.ipynb
│   └── Delivery_Review_Dashboard.ipynb
│
├── visualizations/
│   ├── sales/
│   ├── products/
│   ├── customers/
│   ├── sellers/
│   ├── delivery/
│   └── statistical/
│
├── README.md
└── requirements.txt
```

## Installation & Setup

**1. Clone the repository**

```bash
git clone https://github.com/MariamTahir-07/Olist-Ecommerce-Data-Analysis.git
```

**2. Navigate to the project directory**

```bash
cd Olist-Ecommerce-Data-Analysis
```

**3. Create a virtual environment**

```bash
python -m venv venv
```

**4. Activate the environment**

Windows:

```bash
venv\Scripts\activate
```

**5. Install dependencies**

```bash
pip install -r requirements.txt
```

**6. Launch Jupyter Notebook**

```bash
jupyter notebook
```

Open the notebooks inside the `Notebooks` directory to explore the analysis.

---

## Dataset

**Brazilian E-Commerce Public Dataset by Olist**

The dataset contains approximately 100,000 orders from 2016 to 2018 and includes information about customers, orders, products, sellers, payments, deliveries, and reviews.

Dataset source: [Brazilian E-Commerce Public Dataset by Olist - Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

---

## Conclusion

This project demonstrates how data analytics can transform raw e-commerce data into meaningful insights.

Through data cleaning, exploratory analysis, statistical investigation, and dashboard development, the project identifies patterns in sales, customer behavior, seller performance, and delivery operations.

The findings highlight opportunities to improve customer retention, strengthen seller performance, and enhance delivery experiences.

**The ultimate goal was not just to analyze data, but to translate analytical findings into actionable business insights.**

---

*Developed by [Mariam Tahir](https://github.com/MariamTahir-07) | BS Software Engineering Undergraduate*