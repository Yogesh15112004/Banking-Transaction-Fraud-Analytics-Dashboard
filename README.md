# Banking Transaction & Fraud Analytics Dashboard

## Project Overview

This project is a Banking Transaction & Fraud Analytics Dashboard developed using Power BI and a real-world banking transaction dataset.

The dashboard provides interactive analytics and business insights related to:

- Banking transactions
- Transaction channels
- Customer occupation analysis
- Fraud and risk indicators
- Login attempt monitoring
- Transaction trends
- Financial KPIs

The project demonstrates practical business intelligence and banking analytics visualization using Power BI.

---

# Dashboard Architecture

```text
Banking Dataset (CSV)
          ↓
     Power BI Desktop
          ↓
Interactive Banking Analytics Dashboard
```

---

# Technologies Used

| Technology | Purpose |
|---|---|
| Power BI | Dashboard Development |
| DAX | KPI Calculations |
| Kaggle Dataset | Banking Transaction Data |
| Data Visualization | Business Insights |

---

# Dashboard Features

## Executive KPIs

The dashboard contains key banking metrics including:

- Total Transactions
- Total Transaction Amount
- Average Account Balance
- Total Accounts

---

# Dashboard Visualizations

## 1. Total Transactions KPI

Displays the total number of banking transactions processed.

### Metric

```DAX
Total Transactions =
COUNT(bank_transactions_data_2[TransactionID])
```

---

## 2. Total Transaction Amount KPI

Displays total monetary transaction volume.

### Metric

```DAX
Total Transaction Amount =
SUM(bank_transactions_data_2[TransactionAmount])
```

---

## 3. Average Account Balance KPI

Shows average customer account balance.

### Metric

```DAX
Average Account Balance =
AVERAGE(bank_transactions_data_2[AccountBalance])
```

---

## 4. Total Accounts KPI

Displays total unique customer accounts.

### Metric

```DAX
Total Accounts =
DISTINCTCOUNT(bank_transactions_data_2[AccountID])
```

---

# Dashboard Analytics

## Transaction Type Analysis

### Visualization

- Donut Chart

### Purpose

Analyzes transaction distribution by:

- Credit transactions
- Debit transactions

### Insight

Helps understand transaction behavior patterns.

---

## Transaction Amount by Channel

### Visualization

- Clustered Column Chart

### Channels Included

- ATM
- Branch
- Online

### Purpose

Analyzes transaction amount distribution across banking channels.

---

## Customer Occupation Analysis

### Visualization

- Horizontal Bar Chart

### Occupations Included

- Student
- Doctor
- Engineer
- Retired

### Purpose

Analyzes banking activity across customer occupation categories.

---

## Login Attempts Analysis

### Visualization

- Column Chart

### Purpose

Monitors suspicious login activity and potential fraud indicators.

### Insight

Higher login attempts may indicate risky or suspicious account activity.

---

## Transaction Trend Analysis

### Visualization

- Line Chart

### Purpose

Tracks transaction amount trends over time using transaction dates.

### Insight

Identifies transaction spikes and seasonal patterns.

---

# Interactive Filters

The dashboard includes interactive slicers for:

- Transaction Type
- Login Attempts

These filters allow dynamic dashboard exploration.

---

# Dataset Information

The dataset contains banking transaction records including:

| Column | Description |
|---|---|
| TransactionID | Unique transaction ID |
| AccountID | Customer account ID |
| TransactionAmount | Transaction value |
| TransactionDate | Date of transaction |
| TransactionType | Credit/Debit |
| AccountBalance | Customer account balance |
| CustomerOccupation | Occupation category |
| LoginAttempts | Login activity count |
| Channel | Banking transaction channel |

---

# Dashboard Layout

```text
---------------------------------------------------------
| KPI Cards                                              |
---------------------------------------------------------
| Filters | Login Attempts | Occupation Analysis        |
---------------------------------------------------------
| Transaction Type | Channel Analysis                   |
---------------------------------------------------------
| Transaction Trend Analysis                            |
---------------------------------------------------------
```

---

# Business Insights Generated

- Banking transaction distribution
- Channel performance analysis
- Customer occupation behavior
- Fraud risk indicators
- Login anomaly detection
- Financial trend analysis

---

# Power BI Features Used

- KPI Cards
- Donut Charts
- Column Charts
- Bar Charts
- Line Charts
- Slicers
- DAX Measures
- Interactive Filtering
- Data Formatting

---

# Folder Structure

```text
Banking_Fraud_Analytics_Dashboard/
│
├── Dataset/
│   └── bank_transactions_data_2.csv
│
├── PowerBI/
│   └── Banking_Fraud_Dashboard.pbix
│
├── Screenshots/
│   └── Dashboard.png
│
└── README.md
```

---

# Dashboard Preview

## Banking Transaction & Fraud Analytics Dashboard
<img width="760" height="434" alt="Screenshot 2026-05-16 093958" src="https://github.com/user-attachments/assets/eba3dae2-ad79-4c54-b479-c458dd1088b5" />

---

# Future Enhancements

- Real-time fraud detection
- Machine learning fraud prediction
- Geographic transaction analysis
- Merchant analytics
- Snowflake integration
- Cloud deployment
- Advanced banking KPIs

---

# Learning Outcomes

This project demonstrates practical experience in:

- Power BI dashboard development
- Banking analytics
- Fraud monitoring
- DAX calculations
- KPI reporting
- Interactive visualization
- Business intelligence analytics

---

# Conclusion

This project successfully demonstrates a Banking Transaction & Fraud Analytics Dashboard capable of monitoring financial transactions, identifying suspicious activity indicators, analyzing customer behavior, and generating banking insights using Power BI.

The dashboard provides an interactive and professional analytics solution for banking transaction monitoring.

---

# Author

Yogi

---

# License

This project is created for educational, learning, and portfolio purposes.
