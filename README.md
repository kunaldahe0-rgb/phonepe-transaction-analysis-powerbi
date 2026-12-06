# PhonePe Transaction Analysis Dashboard (Power BI)

An interactive Power BI dashboard and insights report analyzing 3 lakh digital payment transactions and 1.07 lakh users across 4 PhonePe services, built to track transaction value, payment reliability, user behavior and failure causes.

![Dashboard preview](phonepe_dashboard_image.jpeg)

**Full report:** [PDF](PhonePe_Insights_Report.pdf) | [Word](PhonePe_Insights_Report.docx)

## Demo
[Watch the project video](Phone_Pay_powerBI_project_video.mp4)

## Table of Contents
1. [Project Overview](#project-overview)
2. [Tools Used](#tools-used)
3. [Dataset](#dataset)
4. [Headline KPIs](#headline-kpis)
5. [Dashboard Features](#dashboard-features)
6. [Key Insights](#key-insights)
7. [Recommendations](#recommendations)
8. [Data Quality Notes and Limitations](#data-quality-notes-and-limitations)
9. [Method](#method)
10. [Repository Structure](#repository-structure)
11. [Author](#author)

## Project Overview
This project analyzes payment data from 4 services (Money Transfer, Loans, Insurance, Recharge & Bills) for the period 1 Jan 2024 to 30 Dec 2024. The goal is to understand where transaction value comes from, how reliable payments are, why payments fail, and which users drive the business.

## Tools Used
- Microsoft Power BI (dashboard and visuals)
- Power Query (data cleaning and modeling)
- DAX (measures and KPIs)

## Dataset
Source file: [Phonepe-Final-Dataset.xlsx](Phonepe-Final-Dataset.xlsx)

| Table | Rows | Columns |
|---|---|---|
| `All_Users` | 1,07,658 | User_ID, Name, Age, Join_Date |
| `All_Transactions` | 3,00,000 | Transaction_ID, Amount, User_ID, Service, Service Type, Payment_Status, Reason, Date |

- 16 service types across the 4 services.
- No missing values and no duplicate Transaction_IDs or User_IDs. Every transaction maps to a valid user.
- 1,00,761 users made at least one transaction; 6,897 registered users made none in 2024.

## Headline KPIs
| KPI | Value |
|---|---|
| Total transactions | 3,00,000 |
| Total transaction value | ₹347.43 Cr |
| Successful value | ₹333.30 Cr |
| Value lost to failed payments | ₹14.13 Cr (4.07%) |
| Success rate | 96.0% |
| Failure rate | 4.0% (12,007 payments) |
| Average ticket size | ₹11,581 |
| Median ticket size | ₹3,091 |

The average is almost four times the median because a small number of high-value Loan payments pull it up.

## Dashboard Features
- Filters for service, month and payment status
- Transactions over time with month-on-month growth
- Age-segment contribution
- Weekday vs weekend usage
- Top users by transaction value
- Service-wise transaction value analysis
- Insights panel summarizing key findings

## Key Insights

### 1. Loans drive almost three-quarters of the value
![Value by service](charts/01_value_by_service.png)

| Service | Transactions | Value (₹ Cr) | % of value | Avg ticket (₹) | Success rate |
|---|---|---|---|---|---|
| Loans | 50,000 | 253.25 | 72.9% | 50,650 | 95.9% |
| Insurance | 50,000 | 51.29 | 14.8% | 10,258 | 95.8% |
| Money Transfer | 1,50,000 | 37.82 | 10.9% | 2,521 | 96.0% |
| Recharge & Bills | 50,000 | 5.07 | 1.5% | 1,014 | 96.2% |

- Money Transfer has half of all transactions but only 10.9% of value.
- All 25,390 payments above ₹50,000 are Loan payments.

### 2. Monthly value is flat, with no growth trend
![Monthly value](charts/02_monthly_value.png)

- Monthly value stays between ₹27.9 Cr (Feb) and ₹30.4 Cr (Jul). Quarterly value is almost identical (₹86.5 to 87.8 Cr).
- The month-on-month swings of roughly ±5% alternate up and down. They are not a trend.

### 3. Failures are mostly technical, but the costliest ones are in Loans
![Failure reasons](charts/03_failure_reasons.png)

| Failure reason | Count | % of failures | Failed value (₹ Cr) | % of failed value |
|---|---|---|---|---|
| Server error | 4,053 | 33.8% | 4.77 | 33.8% |
| Wrong PIN | 3,315 | 27.6% | 1.32 | 9.4% |
| Insufficient amount | 3,304 | 27.5% | 1.29 | 9.1% |
| Wrong Info | 700 | 5.8% | 3.52 | 24.9% |
| Bank Denied | 635 | 5.3% | 3.22 | 22.8% |

- Server error is the largest cause by count and by value, and it occurs in all four services.
- Wrong Info and Bank Denied occur only in Loans. They are 11% of failures by count but 48% of failed value.
- Loans account for ₹10.2 Cr, or 72%, of all failed value.
- The failure rate is about 4% in every service and every month.

### 4. Core age groups (25 to 54) generate about 70% of value
![Value by age](charts/04_value_by_age.png)

| Age segment | Value (₹ Cr) | % of value | Avg ticket (₹) |
|---|---|---|---|
| 18-24 | 56.83 | 16.4% | 11,692 |
| 25-34 | 79.40 | 22.9% | 11,499 |
| 35-44 | 81.39 | 23.4% | 11,599 |
| 45-54 | 80.83 | 23.3% | 11,568 |
| 55-60 | 48.98 | 14.1% | 11,578 |

Average ticket size is almost identical across segments, so differences in total value come from the number of users in each segment, not from spending per payment.

### 5. Weekday vs weekend shows no real difference
Weekdays have 71.6% of transactions only because the year has 261 weekdays and 104 weekend days. Per day, usage is almost identical (about 823 vs 819 transactions), and so is average ticket size.

### 6. User behavior
- The average user made 3 transactions (median 3, maximum 15). 18.6% of active users made just one.
- The top 10% of users contribute 37.2% of total value.
- 18.2% of payments are ₹1,000 or less, 52.9% are ₹1,000 to 5,000, and 8.5% are above ₹50,000.

## Recommendations
1. **Reduce server errors first.** They are the largest failure cause by count and by value, and fixing them benefits every service.
2. **Add Loan-specific checks.** Validate applicant information and bank eligibility earlier, since Wrong Info and Bank Denied cause almost half of failed value.
3. **Reduce dependence on Loans.** About 73% of value comes from one service, so growing Insurance and Recharge & Bills would diversify risk.
4. **Add in-app PIN and balance guidance.** Wrong PIN and Insufficient Amount cause 55% of failures but only about 18% of failed value, so they are low-cost fixes.
5. **Target the 25 to 54 segments** with offers, and run a campaign to convert the 6,897 registered users who did not transact.
6. **Create growth levers.** Monthly value is flat, so promotions or new features are needed to move it.

## Data Quality Notes and Limitations
- **Dates are inconsistent.** 54% of transactions (1,62,399) are dated before the user's `Join_Date`, and join dates run until Aug 2025 while all transactions are in 2024. Join dates were not used in the analysis.
- **Status and reason columns do not align.** `Payment_Status` and `Reason` use different failure labels (for example, all 700 rows with status "Wrong PIN" have reason "Wrong Info"). Failure causes in this project use `Reason`.
- **The dataset appears synthetic** (for example, exactly 50,000 transactions in each of three services). Findings describe this dataset and are not real PhonePe performance.
- Names are not unique (32,404 repeats), so `User_ID` is used for joins.
- Age segments are custom groupings and are not equal in width.

## Method
1. Loaded both sheets into Power Query and checked data types, nulls and duplicates.
2. Built the data model (Users to Transactions on `User_ID`) and DAX measures for value, count, success rate, failure rate and average ticket.
3. Analyzed value, volume and failures by service, month, age segment and day type.
4. Built the interactive dashboard and summarized the findings.

## Repository Structure
```
phonepe-transaction-analysis-powerbi/
├── README.md
├── PhonePe_Insights_Report.pdf        # full insights report (PDF)
├── PhonePe_Insights_Report.docx       # full insights report (Word)
├── Phonepe-Final-Dataset.xlsx         # source data (Users and Transactions sheets)
├── phonepe_dashboard_image.jpeg       # dashboard screenshot
├── Phone_Pay_powerBI_project_video.mp4  # project demo video
└── charts/                            # insight charts used in this README
    ├── 01_value_by_service.png
    ├── 02_monthly_value.png
    ├── 03_failure_reasons.png
    └── 04_value_by_age.png
```

## Author
**Kunal Dahe**
Aspiring Data Analyst | SQL | Advanced Excel | Power BI
LinkedIn: [linkedin.com/in/kunal-dahe](https://linkedin.com/in/kunal-dahe)
