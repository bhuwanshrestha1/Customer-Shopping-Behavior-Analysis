# 🛒 Customer Shopping Behavior Analysis

An end-to-end data analytics project that explores customer shopping trends using **Python**, **SQL (PostgreSQL)**, and **Power BI**. The project covers the full pipeline — from data cleaning and feature engineering to analytical querying and interactive dashboard visualization.

---

## 📌 Problem Statement

Analyze customer shopping behavior data to uncover actionable insights around purchasing patterns, demographics, product preferences, and promotional effectiveness to support data-driven business decisions.

---

## 🗂️ Project Structure

```
├── customer_shopping_behavior.csv              # Raw dataset (3,900 records)
├── customer_shopping_behavior_analysis.ipynb    # Python notebook – cleaning & feature engineering
├── customer_behavior_sql_queries.sql            # 10 analytical SQL queries (PostgreSQL)
├── customer_behavior.pbix                       # Power BI interactive dashboard
├── Customer-Shopping-Behavior-Analysis.pptx     # Project presentation
├── Problem Statement.png                        # Problem statement visual
├── Deliverables.png                             # Deliverables overview visual
└── README.md
```

---

## 📊 Dataset Overview

The dataset contains **3,900 customer transactions** with **18 attributes**:

| Column | Description |
|---|---|
| Customer ID | Unique identifier for each customer |
| Age | Customer age (18–70) |
| Gender | Male / Female |
| Item Purchased | Product name (25 unique items) |
| Category | Product category — Clothing, Footwear, Outerwear, Accessories |
| Purchase Amount (USD) | Transaction amount ($20–$100) |
| Location | U.S. state (50 states) |
| Size | Product size — S, M, L, XL |
| Color | Product color (25 colors) |
| Season | Spring, Summer, Fall, Winter |
| Review Rating | Customer rating (2.5–5.0) |
| Subscription Status | Yes / No |
| Shipping Type | Express, Free Shipping, Next Day Air, Standard, Store Pickup, 2-Day Shipping |
| Discount Applied | Yes / No |
| Promo Code Used | Yes / No |
| Previous Purchases | Number of past purchases (1–50) |
| Payment Method | Credit Card, Cash, PayPal, Venmo, Debit Card, Bank Transfer |
| Frequency of Purchases | Weekly, Fortnightly, Monthly, Quarterly, Annually, etc. |

---

## ⚙️ Workflow

### 1. Data Cleaning & Feature Engineering (Python)

Using `pandas` in a Jupyter Notebook:

- Handled **37 missing values** in `Review Rating` using category-wise median imputation
- Standardized column names to **snake_case**
- Dropped redundant column (`promo_code_used` — identical to `discount_applied`)
- Engineered new features:
  - **`age_group`** — Segmented customers into Young Adult, Adult, Middle-aged, Senior
  - **`purchase_frequency_days`** — Mapped textual frequency to numeric days

### 2. Data Loading to PostgreSQL

- Used `SQLAlchemy` + `psycopg2` to load the cleaned DataFrame into a PostgreSQL database (`customer_behavior`)

### 3. SQL Analysis (PostgreSQL)

10 analytical queries covering:

| # | Question |
|---|---|
| Q1 | Total revenue by gender |
| Q2 | Discount users who spent above average |
| Q3 | Top 5 products by average review rating |
| Q4 | Average purchase amount: Standard vs Express shipping |
| Q5 | Subscriber vs non-subscriber spend comparison |
| Q6 | Top 5 products with highest discount usage % |
| Q7 | Customer segmentation (New / Returning / Loyal) |
| Q8 | Top 3 most purchased products per category |
| Q9 | Repeat buyer subscription likelihood |
| Q10 | Revenue contribution by age group |

### 4. Power BI Dashboard

Interactive dashboard built from the PostgreSQL data, visualizing key metrics and trends across demographics, products, and purchasing behavior.

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| **Python** (pandas) | Data cleaning, transformation & feature engineering |
| **PostgreSQL** | Data storage & SQL-based analysis |
| **SQLAlchemy** | Python ↔ PostgreSQL connectivity |
| **Power BI** | Interactive data visualization & dashboarding |
| **Jupyter Notebook** | Development environment |

---

## 🚀 Getting Started

### Prerequisites

- Python 3.10+
- PostgreSQL
- Power BI Desktop

### Setup

```bash
# Clone the repository
git clone https://github.com/<your-username>/customer-shopping-behavior-analysis.git
cd customer-shopping-behavior-analysis

# Install dependencies
pip install pandas psycopg2-binary sqlalchemy

# Run the Jupyter Notebook
jupyter notebook customer_shopping_behavior_analysis.ipynb
```

> **Note:** Update the PostgreSQL credentials in the notebook before running the data loading cell.

---

## 📈 Key Insights

- **Male customers** account for ~68% of the customer base
- **Clothing** is the dominant category with the highest transaction volume
- **Discount usage** does not significantly reduce average spend — discount users still spend above the overall average
- **Spring** is the most popular shopping season
- **Free Shipping** is the most commonly used shipping method
- Majority of customers are **non-subscribers**, yet repeat buyers show no strong preference toward subscribing

---

## 📬 Contact

Feel free to reach out for questions or collaboration opportunities!

---

⭐ *If you found this project helpful, consider giving it a star!*
