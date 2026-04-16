# Insurance Analytics Dashboard (Power BI)

##  Project Overview
This project presents an interactive Insurance Analytics Dashboard built using Power BI to analyze policy performance, claim trends, and customer insights. The dashboard helps in understanding key business metrics and supports data-driven decision-making.

---

##  Tools & Technologies
- Power BI
- SQL Server
- CSV Files
- Data Modeling & DAX

---

##  Dataset Details
The project uses two datasets:
- **Policies Dataset** → Contains Policy Number, Policy Type, Premium Amount, Coverage Amount, Customer ID
- **Claims Dataset** → Contains Claim Number, Claim Amount, Claim Status (Pending, Rejected, Settled), Age Group

---

##  Data Processing
- Imported CSV data into Power BI
- Performed data cleaning (handled missing values, formatting)
- Created relationships using **Policy Number & Customer ID**
- Used DAX measures to calculate KPIs

---

##  Key KPIs
- **Total Premium Amount:** 5.97M  
- **Total Coverage Amount:** 600.33M  
- **Total Claim Amount:** 16.90M  

---

##  Dashboard Features

###  Policy Analysis
- Premium amount comparison across policy types (Travel, Health, Auto, Life, Home)
- Active vs Inactive policy distribution

###  Claims Analysis
- Number of claims by status (Rejected, Settled, Pending)
- Claim amount distribution by age group (Adult, Elder, Young Adult)

###  Customer Insights
- Gender-based distribution (Male vs Female)

###  Filters (Slicers)
- Policy Number
- Claim Number
- Customer ID

---

##  Key Insights
- Travel insurance generates the highest premium revenue (~2.5M)
- Majority of policies are active (~58%)
- Highest claim amounts are observed in the Adult age group
- Significant number of claims are rejected, indicating risk patterns

---

## 📷 Dashboard Preview
![Dashboard](InsuranceData_Analysis.png)
