# Marketing Campaign Dashboard (Power BI \+ Python)

![Marketing Overview page](screenshots/overview.png) ![Customer Insights page](screenshots/customer_insights.png)

## Summary

I built a 2-page Power BI dashboard for a marketing manager. It uses a Kaggle marketing dataset of 2,205 customers to show who spends the most, what they buy, where they buy, and how they responded to six campaigns. The latest campaign was accepted by 15.1% of customers but lost 2,952, because break-even needs 27.3%. Seniors are 27.5% of customers but 32.6% of total spend. While building it, I found that the dataset's pre-calculated total (`MntTotal`) missed Gold products, so I rebuilt total spend from the six product columns.

## Business Questions

- Which age group spends the most, and on which products?  
- Which purchase channels are used the most?  
- How did the latest campaign perform compared to earlier ones, and did it make money?  
- Which customers should the next campaign target?

## Data

- Source: iFood marketing dataset from Kaggle (`ifood_df.csv`): [Marketing Analytics](https://www.kaggle.com/datasets/jackdaoud/marketing-data)  
- Based on the public iFood CRM Data Analyst case. The case describes 2,240 customers, but my file has 2,205 rows, so some rows were removed before I got it.  
- 39 columns: age, income, education, marital status, spending on six product categories, purchases by channel, and responses to six campaigns.  
- No customer ID column.  
- Cost per contact (3) and revenue per acceptance (11) are given for the latest campaign only. Earlier campaigns have no cost data.

## What I Did

- **Power Query:** I checked data types and missing values, created `Age_Group`, `Marital_Status` and `Education_Level` columns, and added a `Customer Key` index.  
- **Data model:** I unpivoted product spend, channel purchases and campaign responses into three separate tables. Each one links to the customer table by `Customer Key`.  
- **DAX:** I created measures for total customers, total spend, average spend per customer, share of total spend, campaign acceptance rate, and campaign profit.  
- **Dashboard:** I built two pages with KPI cards and an Age Group slicer that filters every chart.  
- **Validation in Python (pandas):** I reproduced the dashboard totals (2,205 customers, 333 acceptances, 15.1% rate, −2,952 profit), checked for duplicates, and compared responders with non-responders.

## Key Findings

1. **The latest campaign lost money.** 333 acceptances × 11 revenue, minus 2,205 contacts × 3 cost \= **−2,952**. Break-even needs a 27.3% acceptance rate (3 / 11). The actual rate was 15.1%, which was still about twice the best earlier campaign (earlier campaigns ranged from 1.4% to 7.4%).  
2. **No age group was profitable.** Losses by group: Middle-aged −1,039, Seniors −853, Mature Adults −759, Adults −282, Young Adults −19. Middle-aged customers account for about 35% of the loss, because they are the largest group (691 customers) with the lowest response (13.6%).  
3. **Wine is about half of all spending.** Wine is 675,093 of 1,338,042 (50.5%). Meat is second at roughly 27%.  
4. **Seniors have the largest share of spend.** They are 607 customers (27.5%) but 32.6% of spend, at about 719 per customer, about 18% above the overall average of 607\.  
5. **Middle-aged customers spend the least per person among the large groups.** There are 691 of them, spending about 503 each, about 17% below average.  
6. **Store is the top channel.** Store is 46.3% of purchases, Web 32.6%, Catalog 21.1%. The order is the same for Seniors and Middle-aged customers. Seniors use catalog slightly more (23.1% vs 19.1%).  
7. **Adults responded best to the latest campaign (about 19%).** The three other large groups were roughly 14%. Adults still did not reach break-even.  
8. **Only top spenders cleared break-even.** On de-duplicated data (2,021 customers), I split customers into four equal groups by total spend. The top group accepted at 31.0% and made a small profit (+204). The other three groups lost 2,846 combined.

## Data Quality

- **`MntTotal` excluded Gold products.** It understated total spend by 97,146 (7.3% of the true total). I rebuilt total spend from the six product columns so that every chart and KPI uses the same number.  
- **184 exact duplicate rows (8.3%).** The pairs match on all 39 columns, so they look like copy errors, but there is no customer ID to confirm. I kept all rows in the dashboard. On de-duplicated data (2,021 rows), the acceptance rate is 15.4% and profit is −2,642, so the conclusion does not change.

## Recommendations (hypotheses to test)

- Do not contact all customers. At the current response rate, every age group loses money.  
- Test a campaign aimed at the top spending quartile, which was the only group above break-even.  
- Review the offer for Middle-aged customers, since they account for the largest share of the loss.

These come from patterns in the data. The data does not show why they happen.

## Limitations

- **The top-spender result is thin and untested.** Profit is \+204 on 156 acceptances, the break-even rate sits near the low end of the plausible range, and I chose the groups on the same data I measured them on.  
- **Young Adults has only 43 customers (3% of spend).** Their high average spend (about 927\) and response rate are not reliable enough to draw conclusions.  
- **Duplicates could not be confirmed** because there is no customer ID.  
- **Cost and revenue exist only for the latest campaign.**  
- **Channel numbers are purchase counts, not revenue.**  
- **Acceptance rates are per campaign.** A customer who accepted several campaigns appears in each one.  
- **Snapshot data,** so there is no trend over time.

## Files

- `Marketing_Campaign_Dashboard.pbix`: Power BI report  
- `validation.ipynb`: Python validation notebook  
- `screenshots/`: images of both pages (pdf)  
- ifood\_df.csv : dataset file

*Author: Jonibek*