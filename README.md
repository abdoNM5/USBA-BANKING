# U.S. Small Business Administration (SBA) Risk & Economic ROI Dashboard

## 🛑 The Business Problem

The U.S. Small Business Administration (SBA) exists to stimulate the economy by backing loans for small businesses. However, between 1990 and 2014, the SBA deployed over **$112 Billion in capital** but suffered a massive **$13 Billion loss** due to a systemic **18.14% baseline default rate**.

This project acts as a **forensic risk analysis** to isolate exactly:
- **Where** the government was losing money
- **Who** was responsible  
- **How** to optimize future lending to maximize job creation while minimizing financial risk

---

## 🧠 The Methodology (Analytical Branches)

To prevent "analysis paralysis" with such a massive dataset, the problem was deconstructed into four distinct analytical branches:

### 1. **Macro Portfolio Health** (The "What")
- Started with a top-down view to establish baseline metrics
- Built rolling 12-month trendlines to identify historical "risk waves"
- Created a sector variance matrix to flag industries underperforming against the 18% portfolio baseline

### 2. **Loan Structure Risk** (The "How")
- Hypothesized that loan type dictates failure rate
- Engineered a custom DAX Loan Structure Risk Score
- Proved short-term (<5 years) and Revolving Lines of Credit were disproportionately toxic compared to standard, long-term loans

### 3. **Borrower Profile & Economic ROI** (The "Who")
- Government funding goal: job creation, not just profit
- Built scatter plot matrices comparing Cost per Job Created vs. Default Rate %
- Mathematically proved that:
  - **Micro businesses** (0-5 employees) fail at drastically higher rates
  - **Franchises** and Medium/Large businesses have significantly lower failure rates

### 4. **Lender Accountability** (The "Gatekeepers")
- Investigated the banks originating the loans
- Built dynamic Lending Geography model to prove out-of-state lending carries significantly higher default rates
- Engineered a "Top 50 Blacklist" Matrix to identify specific institutions (e.g., Capital One) with highly toxic loan portfolios

---

## 💡 Key Findings & Recommendations

### Critical Insights
The **$13 Billion loss was not due to random economic bad luck**, but rather **systemic flaws in underwriting standards** and specific bad actors.

### Actionable Recommendations for the SBA

#### 1. **Cap Short-Term Revolving Credit**
- Place strict limits on revolving credit lines
- These account for an overwhelming majority of "Flash Crash" defaults (failures in <2 years)

#### 2. **Audit Toxic Lenders**
- Suspend SBA backing for the top 10 worst-performing banks
- Several hold default rates exceeding 60%

#### 3. **Restrict High-Risk Franchises**
- Add specific, repeat-offender franchises (e.g., Econo Lodge, Quiznos) to an immediate "Do Not Lend" watchlist

#### 4. **Pivot to Job Density**
- Shift capital allocation away from highly volatile "Micro" startups (0-5 employees)
- Focus on established Medium-sized enterprises (51+ employees)
- This provides lowest default rates and most stable job retention

---

## 📊 Project Structure

```
SBA-clean/
├── README.md                    # This file
├── .gitignore                   # Git ignore file
├── sba.ipynb                    # Main Jupyter notebook with analysis
├── SBAnational.csv              # Raw SBA dataset (1990-2014)
├── clean_table.parquet          # Cleaned and processed data
├── powerbi_csv/                 # CSV exports for Power BI
│   ├── dim_bank/                # Bank dimension table
│   ├── dim_borrower/            # Borrower dimension table
│   ├── dim_industry/            # Industry dimension table
│   ├── dim_loan/                # Loan structure dimension table
│   └── fact_loan/               # Loan facts table
└── powerbi_export/              # Parquet format exports
    ├── dim_bank/
    ├── dim_borrower/
    ├── dim_industry/
    ├── dim_loan/
    └── fact_loan/
```

---

## 🛠 Technology Stack

- **Python 3.x** - Data processing and analysis
- **Apache Spark (PySpark)** - Distributed data processing
- **Jupyter Notebook** - Interactive analysis and documentation
- **Pandas** - Data manipulation and cleaning
- **Power BI** - Visualization and dashboard creation
- **Hadoop** - Distributed file system
- **Java 17** - Spark runtime

---

## 📋 Data Structure

### Star Schema Design (Dimensional Model)

The cleaned data follows a star schema optimized for Power BI analysis:

**Fact Table: `fact_loan`**
- `LoanNr_ChkDgt` - Degenerate dimension (loan identifier)
- `Borrower_ID` - FK to Borrower dimension
- `Bank_ID` - FK to Bank dimension
- `Loan_ID` - FK to Loan dimension
- `NAICS` - FK to Industry dimension
- Measures: `NoEmp`, `CreateJob`, `RetainedJob`, `DisbursementGross`, `BalanceGross`, `ChgOffPrinGr`
- Dates: `ChgOffDate`, `DisbursementDate`
- Status: `MIS_Status`

**Dimension Tables:**
- **dim_borrower** - Business name, location, urban/rural classification
- **dim_bank** - Bank name and state
- **dim_loan** - Loan term, structure (RevLineCr, LowDoc), approval date, franchise code
- **dim_industry** - NAICS code with industry classification

---

## 🚀 Installation & Setup

### Prerequisites
- Python 3.7+
- Java 17 (OpenJDK or similar)
- Hadoop 3.x
- Spark 3.x

### Environment Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/yourusername/SBA-dashboard.git
   cd SBA-dashboard
   ```

2. **Create a Python virtual environment:**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies:**
   ```bash
   pip install pyspark pandas jupyter plotly
   ```

4. **Configure environment variables:**
   ```bash
   export JAVA_HOME=/path/to/java
   export HADOOP_HOME=/path/to/hadoop
   export PYSPARK_PYTHON=$(which python)
   export PYSPARK_DRIVER_PYTHON=$(which python)
   ```

---

## 📖 Usage

### Running the Analysis

1. **Launch Jupyter Notebook:**
   ```bash
   jupyter notebook sba.ipynb
   ```

2. **Execute cells sequentially:**
   - Cell 1: Initialize Spark session
   - Cell 2: Load SBA raw data
   - Cell 3-8: Data cleaning and validation
   - Cell 9-13: Build dimension tables
   - Cell 14-15: Build fact table and export

### Outputs

The notebook generates:
- `clean_table.parquet` - Cleaned processed dataset
- `powerbi_csv/` - CSV files ready for Power BI import
- `powerbi_export/` - Parquet files for alternative ingestion

### Power BI Import
1. Open Power BI Desktop
2. Get Data → Folder/CSV
3. Point to `powerbi_csv/` directory
4. Load all dimension and fact tables
5. Create relationships using foreign keys

---

## 📈 Key Metrics

- **Total Records Analyzed:** ~27 million+ SBA loans
- **Time Period:** 1990-2014
- **Total Capital Deployed:** $112 Billion
- **Total Loss:** $13 Billion
- **Baseline Default Rate:** 18.14%
- **Processing Platform:** Apache Spark (distributed)

---

## 🔍 Data Quality Improvements Applied

- Standardized city name formatting (uppercase, removed parenthetical info)
- Validated binary fields (RevLineCr, LowDoc)
- Removed null/blank records in critical dimensions
- Currency field normalization (removed $ and comma formatting)
- Removed malformed records with invalid characters

---

## 📝 License

This project is provided for educational and analytical purposes. Ensure compliance with SBA data usage policies.

---

## 👤 Author

Forensic Risk Analyst - SBA Dataset Analysis

---

## 📞 Contact & Questions

For questions about this analysis, please refer to the documentation in the Jupyter notebook or open an issue in this repository.

---

## 🎯 Next Steps for Implementation

1. **Integrate into SBA decision-making:** Present findings to SBA leadership
2. **Automate updates:** Schedule monthly re-runs as new loan data becomes available
3. **Real-time alerts:** Build automated alerts for high-risk lending patterns
4. **Expand to recent data:** Update analysis with 2015-present loan data
5. **Predictive modeling:** Build machine learning models to predict loan defaults before origination

---

**Last Updated:** March 2026
