# Customer Churn Analysis | Python & Jupyter Notebook

## Project Overview

Customer Churn Analysis is an Exploratory Data Analysis (EDA) project focused on understanding customer behavior, identifying churn patterns, and analyzing factors that may influence customer retention.

The project uses Python and Jupyter Notebook to clean, transform, analyze, and visualize customer data to generate meaningful business insights.

The main objective is to understand why customers leave a service, identify customer segments with potential churn risks, and support data-driven customer retention strategies.

## Business Objectives

- Analyze overall customer churn patterns.
- Understand customer behavior across different subscription types.
- Identify churn trends by country, state, and gender.
- Analyze monthly charges and Customer Lifetime Value (CLTV).
- Examine the relationship between customer complaints and churn.
- Evaluate customer satisfaction using CSAT scores.
- Understand the impact of escalations and complaint frequency on customer experience.

## Technologies & Tools

| Technology | Purpose |
|---|---|
| Python | Data analysis and processing |
| Jupyter Notebook | Interactive analysis |
| Pandas | Data cleaning and manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Git & GitHub | Version control and project hosting |

## Dataset Description

The dataset contains customer information, subscription details, financial information, and customer service records.

### Important Dataset Columns

| Category | Columns |
|---|---|
| Customer Information | CustomerID, Customer_name, Gender, DOB |
| Location | Country, State |
| Subscription | Subscription_start_date, Subscription_type, Plan_type, Contract_type |
| Renewal & Cancellation | Renewal_date, Cancellation_date, Cancellation_reason |
| Financial Information | Monthly_charges, CLTV |
| Churn Information | Churn_score, chun_flag |
| Customer Experience | Complaint_date, Escalations, CSAT_score, Complaint_count |

## Project Workflow

### 1. Data Loading
- Imported the dataset into Jupyter Notebook.
- Used Pandas to load and inspect the data.
- Examined dataset dimensions and column information.

### 2. Data Cleaning
- Checked missing values.
- Identified and handled duplicate records.
- Removed unnecessary duplicate entries.
- Checked and corrected data types where required.
- Prepared the dataset for further analysis.

### 3. Data Transformation
- Created additional analytical columns.
- Calculated customer complaint frequency using GroupBy and Transform.
- Prepared customer-level information for analysis.
- Organized subscription and customer information for aggregation.

### 4. Exploratory Data Analysis (EDA)
Analyzed customer data to understand:

- Churn distribution.
- Customer distribution by location.
- Subscription type and contract type.
- Monthly charges and CLTV.
- Customer complaints and escalations.
- Customer satisfaction scores.
- Revenue and churned customer distribution.

### 5. Data Visualization

Used Matplotlib and Seaborn to explore patterns and communicate findings through charts and visualizations.

## Key Business Questions

1. How many customers are churning?
2. Which subscription types have more churn?
3. Which countries and states have higher customer churn?
4. How does monthly revenue vary across customer segments?
5. What is the relationship between complaints and customer churn?
6. How does customer satisfaction relate to customer retention?
7. Which customer segments may require retention strategies?

## Business Insights & Recommendations

The analysis is intended to support business decisions such as:

- Identifying customer segments that require retention attention.
- Monitoring customer complaints and service escalations.
- Understanding customer satisfaction trends.
- Reviewing subscription and contract performance.
- Supporting customer retention and revenue improvement strategies.

*Specific findings and numerical results should be added after completing the analysis.*

## Skills Demonstrated

- Data Cleaning and Preprocessing
- Exploratory Data Analysis (EDA)
- Data Manipulation using Pandas
- NumPy Operations
- GroupBy and Aggregation
- Duplicate Handling
- Data Visualization
- Business Problem Solving
- Analytical Thinking

## How to Run This Project

1. Clone the repository:

   ```bash
   git clone https://github.com/nikhilbehera/Customer_churn.git
   ```

2. Navigate to the project directory:

   ```bash
   cd Customer_churn
   ```

3. Install the required libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```

4. Start Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Open the Customer Churn Analysis notebook and run the cells.

## Author

**Nikhil Kumar Behera**

Aspiring Data Analyst | Python | SQL | Excel | Power BI

- GitHub: [nikhilbehera](https://github.com/nikhilbehera)

---

⭐ If you find this project useful, feel free to explore the repository and share your feedback.
