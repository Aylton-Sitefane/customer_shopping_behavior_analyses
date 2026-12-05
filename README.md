# Customer Shopping Behavior Analysis

## 1. Overview

This project explores customer shopping behavior using Python, SQL, and Power BI. The objective is to analyse purchasing patterns, identify customer preferences, and generate insights that can support data-driven business decisions.

The project follows an end-to-end data analysis workflow, covering data loading, cleaning, exploratory data analysis (EDA), SQL querying, dashboard development, and business reporting.

## 2. Dataset

The project uses the **Customer Shopping Behavior** dataset.

- **Records:** 3,900 customers
- **Features:** 18 columns
- **Data type:** Structured customer and shopping data
- **Main variables:**
  - Customer demographics (age and gender)
  - Product categories and purchased items
  - Purchase amounts
  - Discounts and subscriptions
  - Shipping preferences
  - Previous purchases
  - Customer ratings and purchase frequency

The dataset provides information for exploring customer purchasing habits and identifying relevant business patterns.

## 3. Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data loading, cleaning, transformation, and EDA |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical operations |
| MySQL | Data querying and aggregation |
| SQL | Customer segmentation and business analysis |
| Power BI | Interactive dashboard development |
| Gamma | Presentation creation |
| Jupyter Notebook | Python analysis environment |

## 4. Project Workflow

The project was completed through the following steps:

### Step 1 – Data Loading
- Imported the dataset into Python using Pandas.
- Inspected the dataset structure, dimensions, and data types.
- Reviewed descriptive statistics and initial data distributions.

### Step 2 – Data Cleaning and Preparation
- Identified missing values.
- Handled missing review ratings using category-based median imputation.
- Standardised column names.
- Created age groups using quartiles.
- Transformed purchase frequency into numerical values.
- Identified redundant variables and removed duplicate information.

### Step 3 – Exploratory Data Analysis (EDA)
- Analysed customer demographics.
- Investigated purchasing patterns and product preferences.
- Examined discount usage and subscription behaviour.
- Compared average purchase amounts across different customer groups.
- Explored product ratings and shipping preferences.

### Step 4 – SQL Analysis with MySQL
- Loaded the prepared data into a MySQL database.
- Developed SQL queries to investigate business questions.
- Used aggregation functions, filtering, subqueries, CASE statements, and grouping.
- Analysed customer spending, product performance, discount usage, and customer segments.

### Step 5 – Power BI Dashboard
- Connected the dataset to Power BI.
- Created interactive visualisations and performance indicators.
- Organised the dashboard to communicate key findings.
- Presented customer demographics, purchasing behaviour, and product-related insights.

### Step 6 – Reporting and Presentation
- Created a structured analytical report documenting the methodology, findings, and recommendations.
- Developed a presentation using Gamma to communicate the project's key insights in a clear and accessible format.

## 5. Dashboard

The Power BI dashboard provides an overview of customer shopping behaviour through interactive visualisations.

**Main analytical areas:**
- Customer demographics
- Purchase distribution by product category
- Customer spending patterns
- Discount and subscription analysis
- Product ratings
- Shopping and shipping preferences

**Dashboard preview:**

_Add a screenshot of your Power BI dashboard here._

Example:

`![Power BI Dashboard](images/dashboard.png)`

## 6. Key Results

The analysis produced several relevant findings:

- **Total purchase value:** $233,081.
- **Average purchase amount:** $59.76.
- **Largest product category:** Clothing, representing approximately 44.73% of the total purchase value.
- **Category concentration:** Clothing and Accessories together account for approximately 76.56% of the total purchase value.
- **Customer subscriptions:** Approximately 27% of customers have an active subscription.
- **Discount usage:** Approximately 43% of recorded purchases involved discounts.
- **Average review rating:** 3.75 out of 5.

These findings provide an overview of customer purchasing behaviour and highlight areas that may deserve further business investigation.

*Note: Purchase value represents the sum of recorded purchase amounts and should not automatically be interpreted as accounting revenue or profit.*

## 7. How to Run the Project

### Prerequisites

Make sure you have installed:

- Python 3.10 or later
- Jupyter Notebook
- MySQL Server
- MySQL Workbench (optional)
- Power BI Desktop

### Step 1 – Clone the repository

```bash
git clone https://github.com/Aylton-Sitefane/customer_shopping_behavior_analyses.git

cd customer-shopping-behavior-analysis
```

### Step 2 – Install dependencies

```bash
pip install pandas numpy matplotlib seaborn sqlalchemy pymysql jupyter
```

### Step 3 – Load the dataset

Place the CSV file in the project directory and open the Jupyter Notebook.

```bash
jupyter notebook
```

Open the analysis notebook and execute the cells to reproduce the data loading, cleaning, transformation, and EDA steps.

### Step 4 – Run SQL queries

1. Start your MySQL Server.
2. Create the project database.
3. Import the prepared dataset into a table named `customer`.
4. Open the SQL queries using MySQL Workbench or another SQL client.
5. Execute the queries to reproduce the SQL analysis.

### Step 5 – Open the Power BI dashboard

Open the `.pbix` file using Power BI Desktop.

If necessary, update the data source connection to point to your local dataset or MySQL database, then refresh the report.

## 8. Project Structure

```text
customer-shopping-behavior-analysis/
│
├── customer_shopping_behavior.csv
│
├── customer_behavior.ipynb
│
├── customer_behavior_dashboard.pbix
│
├── customer_behavior_report.docx
│
├── customer_behavior_presentation.pdf
│
├── report.png
│
└── README.md
```


## 9. Business Value

This project demonstrates how data analytics tools can be combined to transform raw customer data into meaningful business insights.

The findings can help businesses:
- Understand customer purchasing behaviour.
- Identify popular product categories.
- Evaluate discount usage.
- Explore customer segmentation opportunities.
- Improve marketing and customer retention strategies.
- Support data-driven decision-making.

## 10. Author

**Data Analyst Portfolio Project**

This project was developed as part of my practical learning and professional development in Data Analytics.

**Technologies:** Python | SQL | MySQL | Power BI

[LinkedIn](https://www.linkedin.com/in/aylton-sitefane-a8380b258/) | [GitHub](https://github.com/Aylton-Sitefane)

---

*If you find this project useful, feel free to explore the repository and share your feedback.*