# Loan Default Risk Analysis using SQL

I made this project to practise SQL on a lending problem, because I want to work in credit risk / BFSI analytics. The main questions I wanted to answer were: who is defaulting, how much money is stuck, and what could the lender do about it?

The data is **synthetic** (practice data, not from a real lender), as of 30-Sep-2026. It has 800 customers, 1,500 loans, 34,195 installments, 708 collateral records and 142 defaults.

## How the tables connect
```mermaid
erDiagram
    customers     ||--o{ loans       : takes
    loan_products ||--o{ loans       : defines
    loans         ||--o{ repayments  : has
    loans         ||--o{ collaterals : "secured by"
    loans         ||--o| defaults    : "may have"
    customers { int customer_id PK
        varchar state
        varchar employment_type
        decimal annual_income
        smallint credit_score }
    loan_products { int product_id PK
        varchar loan_type
        tinyint is_secured }
    loans { int loan_id PK
        int customer_id FK
        int product_id FK
        decimal loan_amount
        date disbursal_date
        varchar status
        decimal outstanding_principal }
    repayments { int repayment_id PK
        int loan_id FK
        smallint days_past_due }
    collaterals { int collateral_id PK
        int loan_id FK
        decimal asset_value }
    defaults { int default_id PK
        int loan_id FK
        date default_date
        decimal outstanding_amount
        decimal recovery_amount }
```

## What I found

- **Credit score matters a lot.** Loans to people scoring below 600 defaulted 27.3% of the time. For 750+ it was only 2.5%.
- **Counting loans doesn't show the full picture.** 9.5% of loans defaulted, but they make up 14.7% of the outstanding principal. So far 40.8% of the defaulted amount has been recovered.
- **Home and Education loans are the big ones.** Together they are about 76% of the defaulted exposure.
- **Some Business loans have no collateral record.** 94 out of 224, with Rs 2.45 Cr outstanding, even though the product is marked as secured. Their default rate (11.7%) is close to the others (10.8%), so I see this as a data or policy question, not proof of higher risk.
- **Newer loans are not really safer.** When I compared defaults within the first 12 months, every year from 2022 to 2025 was between 4.4% and 5.7% (2025 includes Jan-Sep loans only).

## What I would suggest

1. Recheck the approval cut-off or pricing for scores below 600.
2. Find out why those Business loans have no collateral record.
3. Look more closely at Education and large Home loans.
4. Follow up early with accounts that are 1-30 days late.
5. Gig Workers default at 15.9%, so stronger income checks could be tested for them.

## Mistakes I fixed along the way

- My days-past-due buckets had wrong boundaries, so some installments landed in the wrong group.
- My month-on-month default query skipped months with zero defaults. A recursive CTE fixed it.
- I first thought 2026 was a weak year. It only has disbursals up to June, and compared with Jan-Jun 2025 it is about 27% higher.

## Limitations

The data is synthetic, so these results show my approach and not how the real market behaves. Some groups also have very few defaults, so small differences could just be chance.

## How to run it

1. Run `setup/credit_risk_db.sql` in MySQL 8.x. Note that it drops and recreates `credit_risk_db`.
2. Run the query files in folder order:
   - `01_exploration`: getting to know the data (Q1-Q7)
   - `02_risk`: portfolio and default analysis (Q8-Q26)
   - `03_recovery`: losses and recovery (Q27-Q28)
   - `04_kpis`: headline numbers (Q29)

I tested the queries on MariaDB 10.11 (collation changed to `utf8mb4_general_ci`).

**SQL used:** joins, CTEs (including recursive), subqueries, CASE, aggregations and window functions (RANK, LAG, running total).
