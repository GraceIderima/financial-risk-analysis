# Financial-risk-analysis
This project simulates the work of a financial risk analyst by analysing a banking dataset containing 50,000+ transactions, customer accounts, and loan records. The goal was to identify suspicious transaction patterns and assess loan default risk, two of the most critical concerns for any financial institution.

### Tools: SQL | DB Browser for SQLite

Dataset: Finance Fraud and Loans dataset - TestDataBox (from Kaggle)

In the real world, banks lose billions annually to fraud and loan defaults. This analysis demonstrates how SQL can be used to surface high-risk accounts, detect behavioral anomalies, and support data-driven credit risk decisions.

## Part 1 (Data Cleaning)

Before any analysis, the dataset was assessed for quality issues, a step that real analysts perform before trusting any data.
Issues were found and resolved, they included:
- 509 duplicate transactions removed. 
- Null values removed across transactions, accounts, loans, customers, and addresses. 
- 261 future-dated transactions removed (invalid in historical data). 
- 7 future-dated account opening dates removed. 
- 2 loans with future start dates removed.
- 25 customers with future dates of birth removed. 
- Date formats and text formatting verified as consistent across all tables. 

## Part 2 (Fraud Detection) 
### A. Suspicious Transaction Analysis

#### Q1: What transactions are significantly above average?
Transactions above 1.5x the average amount ($3,756) were flagged as suspicious. 12,035 transactions (24%) met this threshold, with an average suspicious amount of $4,381.
Banks use threshold-based flagging as a first line of fraud detection. Transactions significantly above a customer's or population's average are automatically reviewed.

#### Q2: Which transaction types have the highest average amounts?
All four transaction types (Transfer, Deposit, Payment, Withdrawal) showed similar average amounts ranging from $2,496 to $2,516, with Transfers marginally highest.
In real banking data, transfers and withdrawals typically carry higher fraud risk due to their irreversible nature. This analysis would be the starting point for deeper investigation.

#### Q3: Which branches have the highest transaction volumes?
Branch 50 processed the highest volume with 1,032 transactions. Branch 47 had the highest average transaction amount at $2,574 despite being third in volume.
Branch-level monitoring helps banks identify geographic hotspots for suspicious activity, which can indicate organized fraud rings operating in specific locations.

#### Q4: Are there accounts with suspiciously high transaction frequencies?
26 accounts were flagged for processing more than 43 transactions (1.5x the average of 29.22). The most active was Account 200118 with 77 transactions totaling $184,478.
High frequency trading on a personal or business account can indicate account takeover fraud, money mules, or automated fraudulent transactions.

#### Q5: Are there accounts sending money to many different destinations?
10 accounts were flagged for sending money to an unusually high number of unique destinations. Account 200118 sent every single transaction to a different account— 77 transactions, 77 unique destinations.
Sending money to many unique destinations is a classic money laundering red flag, known as "smurfing" or structuring. Compliance teams at banks actively monitor for this pattern.

### B. Loan Default Risk Analysis. 

#### Q1: What percentage of loans are overdue?
Of 316 total loans, 72.15% are active, 17.09% are paid off, and 10.76% (34 loans) are overdue.
A 10.76% default rate is a key metric for a bank's credit risk team. It feeds directly into provisioning decisions, that is how much capital the bank sets aside to cover potential losses.

#### Q2: Do higher interest rates correlate with overdue loans?
Surprisingly, overdue loans had the lowest average interest rate (8.11%), compared to active loans (9.12%) and paid off loans (8.55%).
This challenges the common assumption that high interest rates drive default. In practice, this finding would prompt analysts to look beyond rate to other factors like income, employment status, and loan purpose.

#### Q3: Which customer types default the most?
Individual customers had the highest default rate at 11%, closely followed by Large Enterprise at 10.89%. Small Business had the lowest at 8.75%.
Customer segmentation is central to credit scoring models. Banks use default rates by segment to adjust lending criteria, interest rates, and credit limits for different customer profiles.

#### Q4: What is the average loan amount for overdue loans?
Overdue loans had the lowest average loan amount at $49,136, compared to active ($51,337) and paid off ($53,703) loans.
Combined with the interest rate finding, this suggests that neither loan size nor interest rate alone drives default in this dataset, pointing analysts toward behavioral and demographic factors instead.

#### Q5: Are there accounts with both suspicious transactions AND overdue loans?
One account (200397) was identified as having both suspicious transaction activity (44 transactions totaling $120,773) and an overdue loan of $78,956.
This is the an finding, as in a real bank, the intersection of transaction anomalies and credit default is the highest risk profile possible. This account would be immediately escalated to the fraud and credit risk teams for joint investigation—a process known as cross-functional risk review.

## Takeaways:
- Loan default risk in this dataset is not driven by interest rate or loan size alone, suggesting behavioral factors are more important predictors. 
- Account 200118 is the most suspicious account, flagged for both high transaction frequency and sending every transaction to a unique destination, a strong money laundering indicator. 
- Account 200397 represents the highest overall risk profile, combining suspicious transaction behavior with active loan default. 
- Data quality issues affected all core tables and were resolved before analysis, ensuring findings are based on clean, reliable data. 
Skills Demonstrated: SQL joins, subqueries, aggregate functions, CASE WHEN, data cleaning, outlier detection, fraud pattern analysis, credit risk analysis, data quality assessment. 
