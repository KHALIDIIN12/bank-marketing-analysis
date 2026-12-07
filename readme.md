# Bank Marketing Campaign Analysis

## Tools Used
Python, Pandas, SQL, Tableau

## Project Overview
This project looks at data from 41,176 bank customers. The bank made phone calls to sell a term deposit. The goal was to find out which customers are most likely to say yes. This helps the bank save money and target the right people.

## Data Cleaning
- Removed 12 duplicate rows.
- Fixed the pdays column. The number 999 meant the customer was never called before. I made a new column called previously_contacted to track this.
- Checked the unknown categories. I kept them because some unknown values showed a clear pattern in the data.   

## Key Findings
1. The Age U-Curve. Middle-aged customers between 30 and 49 have the lowest conversion rate at under 10 percent. Seniors over 60 have a huge spike and convert at over 40 percent.
2. Job Impact. Students convert at 31 percent and retired people convert at 25 percent. Blue-collar workers are the lowest at 6.9 percent.
3. Volume vs Rate. Admin staff have a steady 12.9 percent rate. But there are over 10,000 of them so this is a very reliable group to target.
4. Statistical Proof. A Chi-Square test proved that the job differences are real and not just random luck. The p-value was less than 0.05.

## Business Recommendation
The bank should stop wasting money calling blue-collar workers. Instead, they should focus their budget on retirees over 60 and admin staff. They should also limit calls to 3 attempts per customer.