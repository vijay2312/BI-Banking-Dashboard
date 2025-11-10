# Power BI Banking Analysis Dashboard

This is a comprehensive, 4-page Power BI dashboard designed to analyze and visualize key banking performance indicators (KPIs) for a portfolio of **2,940 clients**.

The project transforms raw banking data into actionable insights, allowing stakeholders to view a high-level summary and drill down into detailed analyses of loans, deposits, and client cohorts. The dashboard features interactive filters for timeframes, banking relationship, gender, and institution advisor.

---

### Tools Used
* **Power BI:** Used for data modeling, analysis, and visualization.
* **(Add DAX here if you wrote custom measures)**
* **(Add Power Query here if you used it for cleaning data)**

---

### Dashboard Pages

This dashboard is composed of four main pages:

#### 1. Home
The "Home" page serves as a main landing page, displaying the highest-level, unfiltered KPIs for the entire client portfolio, including:
* **Total Clients:** 2,940
* **Total Loan:** $4.38bn
* **Total Deposit:** $3.77bn

![Home Page](Home.png)

#### 2. Loan Analysis
This page provides a deep dive into the **$276.65M loan portfolio** (for a filtered cohort). It allows for analysis by:
* Bank Loan by Banking Relationship
* Bank Loan by Income Band
* Bank Loan by Nationality
* Loan & Credit Card Balance by Engagement Timeframe

![Loan Analysis Page](Loan_Analysis.png)

#### 3. Deposit Analysis
This page details the **$235.28M in total deposits** (for a filtered cohort). It visualizes:
* Total Deposit by Engagement Timeframe
* Bank Deposit by Income Band
* Deposit trends by Nationality
* Breakdowns for Savings, Checking, and Foreign Currency accounts

![Deposit Analysis Page](Deposit_Analysis.png)

#### 4. Summary
The "Summary" page provides a detailed financial overview. This view can be filtered to analyze specific cohorts. For example, the view below is filtered for a specific advisor, showing metrics for **176 clients**:
* **Total Loan:** $276.65M
* **Total Deposit:** $235.28M
* **Total Fees:** $10M
* **Foreign Currency Amt:** $5.38M

![Summary Page](Summary.png)
