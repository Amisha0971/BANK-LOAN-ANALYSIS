# 🏦 Bank Loan Analysis – Capstone Project

This project focuses on analyzing a bank's lending activities to evaluate **loan performance, borrower behavior, and portfolio health** using **Excel, SQL, Power BI, and Python**.  
The analysis tracks key lending KPIs and presents insights through interactive dashboards to support data-driven lending decisions.<br>
The same problem statement was solved in Excel, SQL, Python, and Power BI, and the results were cross-checked.

---

## 📌 Project Overview

The **Bank Loan Analysis** project is an end-to-end analytics solution that examines loan applications, funded amounts, repayments, and borrower characteristics.

The project covers:
- Loan portfolio performance
- Good Loans vs Bad Loans analysis
- Month-to-Date (MTD) and Month-over-Month (MoM) trends
- Regional, borrower, and loan purpose patterns

---

## 🎯 Business Objective

The objective of this project is to:
- Monitor total loan applications, funded amounts, and repayments
- Evaluate Good Loan vs Bad Loan performance
- Track MTD and MoM trends for key KPIs
- Analyze loans by state, purpose, term, employment length, and home ownership
- Assess overall portfolio quality and credit risk

---

## 🛠️ Tools & Technologies

- **Microsoft Excel**
- **SQL (MySQL)**
- **Power BI Desktop**
- Power Query
- **Python (Jupyter Notebook)**

---

## 🔄 Project Workflow

## 🔄 Project Workflow

1. Reviewed loan domain concepts and the problem statement's KPI requirements
2. Prepared the data (converted text date columns to DATE type in SQL)
3. Calculated KPIs with SQL queries → [View SQL Queries](./Finance_loan.sql)
4. Solved the same KPIs with Excel pivot tables and Python (pandas) → [View Python Notebook](./Bank%20Loan%20Analysis.ipynb)
5. Compared results across Excel, SQL, Python, and Power BI
6. Built a data model with a Date table in Power BI, and created DAX measures for KPIs, MTD, previous month, and MoM analysis
7. Developed 3 interactive dashboards with filters and drill-downs → [View Dashboards PDF](./BANK_LOAN_ANALYSIS_PROJECT%20DASHBOARD.pdf)
---

## 📊 Dashboards Created

### 1️⃣ Summary Dashboard

![Summary Dashboard](./Bank%20Loan%20Summary%20Dashboard.png)

**KPIs included:**
- Total Loan Applications
- Total Funded Amount
- Total Amount Received
- Average Interest Rate
- Average Debt-to-Income (DTI)
- Good Loan vs Bad Loan Percentage
- MTD and MoM comparisons

---

### 2️⃣ Overview Dashboard

![Overview Dashboard](./Bank%20Loan%20Overview%20Dashboard.png)

**Visual analysis includes:**
- Monthly trend by issue date
- State-wise funded and received amounts (map)
- Loan term distribution (36 vs 60 months)
- Employee length analysis
- Loan purpose breakdown
- Home ownership analysis

---

### 3️⃣ Details Dashboard

<img width="996" height="570" alt="Screenshot 2026-08-19 122206" src="https://github.com/user-attachments/assets/e40420f6-1613-47a2-bb72-b270bacd464f" />
<br>

- Loan-level detailed table
- Borrower details, loan purpose, grade, funded amount, interest rate, and collections
- Used for detailed reporting and analysis

---

## 📈 Key Insights (From Dashboard)
- 86.2% of loans are Good (Fully Paid or Current), and 13.8% are Bad (Charged Off)
- Bad loans: $65.5M funded, but only $37.3M received, a $28.2M shortfall
- December vs November: applications +6.9%, funded amount +13.0%, amount received +15.8%
- Most loan applications come from states like CA, NY, and FL
- Debt consolidation is the most common loan purpose
---

## 💡 Business Recommendation

Bad loans show a $28.2M recovery gap. Further analysis by loan term, grade, and purpose can help identify which segments need tighter approval criteria.

---

## 🧠 Skills Demonstrated

- Financial & Banking Data Analysis
- SQL Aggregations and KPI Calculations
- Python-based Data Validation
- Cross-tool Validation (Excel, SQL, Python, Power BI)
- Data Modeling (Star Schema)
- DAX Measures (MTD, MoM, KPIs)
- Power BI Dashboard Design

---

## 📁 Project Files

| File | Description |
|---|---|
| [Finance_loan.sql](./Finance_loan.sql) | All SQL queries for KPI calculations |
| [Bank Loan Analysis.ipynb](./Bank%20Loan%20Analysis.ipynb) | Python notebook for EDA and validation |
| [financial_loan.csv](./financial_loan.csv) | Raw dataset (38,576 loan records) |
| [BANK_LOAN_ANALYSIS_PROJECT.pbix](./BANK_LOAN_ANALYSIS_PROJECT.pbix) | Power BI source file |
| [BANK_LOAN_ANALYSIS_PROJECT DASHBOARD.pdf](./BANK_LOAN_ANALYSIS_PROJECT%20DASHBOARD.pdf) | All 3 dashboards in PDF |
| [Bank Loan Analysis project-DESKTOP-6T3AV6G.xlsx](./Bank%20Loan%20Analysis%20project-DESKTOP-6T3AV6G.xlsx) | Excel analysis file |
| [Bank_Loan_Analysis_Documentation.docx](./Bank_Loan_Analysis_Documentation.docx) | Full project documentation |
| [Bank Loan Query Document.docx](./Bank_Loan_Query_Document.docx) | Query Documentation |

---

## ✅ Conclusion

This project demonstrates a complete **banking analytics workflow** using Excel, SQL, Python, and Power BI.  
It highlights the ability to monitor loan portfolios, evaluate credit risk, and present actionable insights through professional dashboards to support lending and risk-management decisions.

---

## 👩‍💻 Author

**Amisha Ninawe**  
 Data Analyst | SQL | Power BI | Python | Excel  
⭐ Feel free to star this repository if you find it useful!
