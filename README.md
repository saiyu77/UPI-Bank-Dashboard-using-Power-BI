# UPI-Bank-Dashboard-using-Power-BI
An interactive 2-page Power BI dashboard analysing 250K UPI transactions in India (2024), with drill-through to per-bank details.

## Screenshots
![Overview](screenshots/01-overview.png)
![Drill_Through](screenshots/02-drill-through.png)
![Bank details](screenshots/03-bank-details.png)

## Dataset
Kaggle: UPI Transactions 2024 Dataset [https://www.kaggle.com/datasets/skullagos5246/upi-transactions-2024-dataset]. 250K transactions with bank, state,
device type, age group, merchant category, amount and status.
Note: the data appears synthetic, so findings describe this dataset
and not real-world UPI behaviour.

## What I did
- Reviewed and profiled the data in Power Query
- Built measures in DAX (e.g. success rate)
- Created sort columns so days and age groups display in order
- Added drill-through, slicers, and cross-filtering between visuals

## Key findings
- 95% of transactions succeeded; 5% failed
- SBI has the most transactions (63K), followed by HDFC (37K) and ICICI (30K)
- Transaction value was stable across quarters (~₹20.7M per quarter for SBI)
- Grocery is the top merchant category; 26-35 is the largest age group
- Android accounts for about 75% of SBI transactions

## Tools
Power BI Desktop, Power Query, DAX

## How to open
Download the `.pbix` file and open it in Power BI Desktop (free for Windows).
