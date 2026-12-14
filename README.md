# 🏦 Power BI Project 3 – HDFC Bank Executive Analytics Dashboard

### Star-Schema Data Modeling, Multi-Table Power Query, DAX Measures & 3-Page Banking Intelligence Report

> An end-to-end Microsoft Power BI banking analytics solution built on a 7-table Star Schema to evaluate branch deposit mobilization against targets, monitor retail & commercial loan portfolios, and benchmark branch-level transaction performance across India.

---

## 👨‍💻 Author

**Jash Dolar**  
GitHub: [@JashDolar09](https://github.com/JashDolar09)

---

## 🎥 Project Explanation Video

A walkthrough video covering the 7-table Star Schema data model, Power Query transformations, DAX calculations, interactive slicers, and 3-page report navigation will be added below.

- **Video Walkthrough:** *https://drive.google.com/file/d/16IeChL-jwUWwjdev3zdYloNg8rFDVdx1/view?usp=sharing*

---

## 📌 Project Overview

This project demonstrates enterprise-grade **Business Intelligence & Banking Data Analytics** using **Microsoft Power BI Desktop**. Working with **769,606 total records** across **7 relational CSV tables**, the report tracks banking KPIs across **500 branches**, **100,000 customer accounts**, and **10 banking products** over a 3-year period (`2023–2025`).

### Core Power BI Capabilities Implemented

- **🌟 Star-Schema Data Modeling:** Designed a multi-fact relational model (`1-to-many relationships`) connecting 4 dimension tables with 3 fact/target tables.
- **🔄 Power Query (M Language) Engineering:** Standardized headers, enforced data types, engineered composite `DateKey` values for monthly branch targets, and computed Indian Financial Year (`FY`) periods.
- **🧮 Banking DAX Measures:** Built custom DAX calculations for Deposits, Target Achievement %, YoY Deposit Growth, Loan Book, Active Loans, EMI Collection, and Branch Transaction metrics.
- **📑 Multi-Page Executive Navigation:** Structured a cohesive 3-page report with an HDFC-branded navigation sidebar and synchronized dropdown slicers.
- **🗺️ Geospatial & Hierarchical Drill-Downs:** Enabled city-level India map visuals and multi-level branch hierarchy matrices (`Region → Zone → City → Branch`).

---

## 📋 Project Information

| Attribute | Details |
| :--- | :--- |
| **Project Name** | Power BI Project 3 – HDFC Bank Analytics Dashboard |
| **BI Tool** | Microsoft Power BI Desktop |
| **Report File** | `HDFC_Bank_Dashboard.pbix` |
| **Data Model Architecture** | Multi-Fact Star Schema (7 Tables) |
| **Total Records Processed** | 769,606 rows across 7 CSV datasets |
| **Data Preparation** | Power Query Editor (M Language) |
| **Calculations** | DAX (Data Analysis Expressions) |
| **Domain** | Banking & Financial Services Analytics |
| **Repository** | `JashDolar09/Power_BI_Project_3` |

---

## 🗂️ Data Model & Dataset Architecture (7 Tables)

### Dimension Tables (4)

| Table Name | Records | Key Columns | Description |
| :--- | :---: | :--- | :--- |
| **`DimBranch`** | 500 | `BranchID`, `BranchName`, `City`, `Zone`, `Region` | Branch master across 8 major cities, zones, and 5 regions |
| **`DimDate`** | 1,096 | `DateKey`, `Date`, `Year`, `Quarter`, `Month`, `MonthName`, `Financial Year` | Calendar table (`2023–2025`) enriched with Indian FY (`Apr–Mar`) |
| **`DimProduct`** | 10 | `ProductCode`, `ProductName` | Banking products (`Savings`, `Current`, `Salary`, `FD`, `Home/Personal/Vehicle/Education/Business Loan`, `Credit Card`) |
| **`DimAccount`** | 100,000 | `AccountID`, `BranchID`, `ProductCode`, `CustomerName` | Customer account master linked to branches and products |

### Fact & Target Tables (3)

| Table Name | Records | Key Columns | Description |
| :--- | :---: | :--- | :--- |
| **`FactTransactions`** | 500,000 | `TransactionID`, `DateKey`, `AccountID`, `BranchID`, `ProductCode`, `TransactionType`, `Amount` | Granular banking transactions (`Deposit`, `Withdrawal`, `UPI`, `NEFT`, `RTGS`, `ATM`, `EMI`) |
| **`FactLoanRepayments`** | 150,000 | `RepaymentID`, `DateKey`, `AccountID`, `BranchID`, `ProductCode`, `EMIAmount`, `OutstandingBalance` | Loan repayment schedules, EMI inflows, and outstanding loan balances |
| **`BranchDepositTargets`** | 18,000 | `BranchID`, `Year`, `Month`, `DateKey`, `DepositTarget` | Monthly deposit mobilization targets assigned per branch |

---

## 🔄 Power Query – Data Preparation & Transformation

Before loading into the Power BI data model, the following transformations were performed in **Power Query Editor**:

1. **Multi-File Import & Profiling:** Imported all 7 CSV tables simultaneously and audited data quality (`100% Valid, 0% Error, 0% Empty`).

2. **Header Promotion:** Applied *Use First Row as Headers* on `DimProduct`, `DimBranch`, and `DimAccount` to standardize schema names.

3. **Engineered `DateKey` in `BranchDepositTargets`:** Created a numeric `DateKey` (`YYYYMM01`) column to link monthly branch targets directly with `DimDate[DateKey]`:

   ```powerquery
   [Year] * 10000 + [Month] * 100 + 1
   ```

4. **Engineered `Financial Year` in `DimDate`:** Added an Indian banking Financial Year (`Apr–Mar`) column for executive slicing:

   ```powerquery
   if [Month] >= 4 then Text.From([Year]) & "-" & Text.End(Text.From([Year] + 1), 2) else Text.From([Year] - 1) & "-" & Text.End(Text.From([Year]), 2)
   ```

5. **Data Type Enforcement & Sorting:** Set `DateKey` and count fields to `Whole Number`, monetary fields to `Decimal/Whole Number`, and sorted `DimDate[MonthName]` chronologically by `DimDate[Month]`.

---

## 🧮 DAX Measures Created

### Page 1 – Deposits vs Targets

```dax
Total Deposits = CALCULATE(SUM('FactTransactions'[Amount]), 'FactTransactions'[TransactionType] = "Deposit")

Deposit Target = SUM('BranchDepositTargets'[DepositTarget])

Achievement % = DIVIDE([Total Deposits], [Deposit Target], 0)

Variance = [Total Deposits] - [Deposit Target]

YoY Deposit Growth =
VAR PrevYearDeposits = CALCULATE([Total Deposits], DATEADD('DimDate'[Date], -1, YEAR))
RETURN DIVIDE([Total Deposits] - PrevYearDeposits, PrevYearDeposits)
```

### Page 2 – Loan Portfolio Breakdown

```dax
Total Loan Book = SUM('FactLoanRepayments'[OutstandingBalance])

Active Loans = DISTINCTCOUNT('FactLoanRepayments'[AccountID])

EMI Collection = SUM('FactLoanRepayments'[EMIAmount])
```

### Page 3 – Branch Performance

```dax
Total Branches = DISTINCTCOUNT('DimBranch'[BranchID])

Total Transactions = COUNTROWS('FactTransactions')

Avg Transaction Value = AVERAGE('FactTransactions'[Amount])
```

---

## 📚 Report Pages & Visual Breakdown

### 📊 Page 1: Deposits vs Targets Dashboard

Evaluates actual deposit mobilization against assigned branch targets across time, products, and regions.

- **Slicers (7 Dropdowns):** `Financial Year`, `Quarter`, `Month`, `Region`, `Zone`, `BranchName`, `ProductName`
- **KPI Cards:** `Total Deposits` (`₹17.77 Bn`), `Deposit Target` (`₹493.21 Bn`), `Achievement %` (`3.60%`), `YoY Deposit Growth` (`49.85%`)
- **Visuals:**
  - Actual Deposits vs Target (Clustered Column Chart by Month)
  - Deposit Trend (Line Chart by Quarter)
  - Deposits by Product Type (Donut Chart)
  - Geographic Deposit Distribution (India Bubble Map by City)
  - Deposit Performance by Branch Hierarchy (Expandable Matrix: `Region → Zone → City → Branch`)

### 💳 Page 2: Loan Portfolio Breakdown

Monitors outstanding loan exposure, active borrower accounts, and quarterly EMI collections across loan products.

- **Slicers (6 Dropdowns):** `Financial Year`, `Quarter`, `Region`, `Zone`, `BranchName`, `ProductName`
- **KPI Cards:** `Total Loan Book` (`₹375.67 Bn`), `Active Loans` (`77,775`), `EMI Collection` (`₹3.83 Bn`), `Total Outstanding Balance`
- **Visuals:**
  - Loan Portfolio by Product (Treemap across Business, Vehicle, Education, Home & Personal Loans)
  - Outstanding Loan Amount by Product (Horizontal Bar Chart)
  - EMI Collection Trend (Quarterly Line Chart)
  - Loan Exposure by Geography (India Bubble Map by City)
  - Loan Distribution by Product (Donut Chart)
  - Loan Portfolio Matrix (`Region → Zone → Branch`)

### 🏛️ Page 3: Branch Performance Dashboard

Benchmarks operational transaction volume, channel mix, and deposit contribution across the 500-branch network.

- **Slicers (5 Dropdowns):** `Financial Year`, `Quarter`, `Region`, `Zone`, `BranchName`
- **KPI Cards:** `Total Branches` (`500`), `Total Transactions` (`500K`), `Avg Transaction Value` (`₹250.17K`), `Total Deposits` (`₹17.77 Bn`)
- **Visuals:**
  - Branch Network Performance (India Bubble Map by City)
  - Deposits by Region (Horizontal Bar Chart)
  - Transactions Trend (Quarterly Line Chart)
  - Transaction Type Distribution (Donut Chart across `EMI`, `ATM`, `RTGS`, `NEFT`, `Withdrawal`, `UPI`, `Deposit`)
  - Branch Performance Scorecard (Matrix comparing `Deposits` and `Total Transactions` by `Region → Zone → Branch`)

---

## 🎨 Dashboard Design & Brand Theme

| Element | Colour Name | Hex Code | Usage |
| :--- | :--- | :--- | :--- |
| **Primary Brand** | HDFC Navy Blue | `#071D49` | Top header bar, left navigation sidebar, primary chart bars |
| **Accent Highlight** | HDFC Crimson Red | `#ED232A` | Active page navigation indicator & alert highlights |
| **Canvas Background** | Soft Cool Grey | `#F4F6F9` | Dashboard canvas background for card contrast |
| **Card Surface** | Pure White | `#FFFFFF` | KPI cards, slicers, and visual containers |

---

## 📁 Repository Structure

```text
Power_BI_Project_3/
│
├── Dataset/
│   ├── BranchDepositTargets.csv
│   ├── DimAccount.csv
│   ├── DimBranch.csv
│   ├── DimDate.csv
│   ├── DimProduct.csv
│   ├── FactLoanRepayments.csv
│   └── FactTransactions.csv
│
├── Sample Dashboard Image/
│   ├── Page 1 - Deposit vs Targets.jpg
│   ├── Page 2 - Loan Portfolio.jpg
│   └── Page 3 - Branch Performance.jpg
│
├── Screen Shoot/                 # Final Power BI report & data model screenshots
├── HDFC_Bank_Dashboard.pbix      # Main 3-page Power BI Desktop report file
└── README.md                     # Project documentation
```

---

## 🎯 Key Learning Outcomes

- Architected a **7-table Star Schema** handling over **769K rows** without circular or ambiguous filter paths.
- Bridged monthly target tables (`Year` + `Month`) with daily calendar tables (`DateKey`) using **Power Query custom columns**.
- Developed **11+ dynamic DAX measures** using `CALCULATE`, `DIVIDE`, `DISTINCTCOUNT`, and `DATEADD` time-intelligence functions.
- Built an executive-ready **3-page HDFC Bank BI report** with cross-filtering, drill-down matrices, and geospatial mapping.

---

## 🚀 GitHub Version History

1. **Initial Commit** – Added `HDFC_Bank_Dashboard.pbix`, 7 source datasets, and reference layouts.
2. **Documentation & Screenshots Commit** – Added final report screenshots and structured `README.md` documentation.