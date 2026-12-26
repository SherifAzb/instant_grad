# CIB Customer Insights Case Study

This is the graduation project from the Instant Software Solutions data analysis program: a CIB customer insights case study built on the Olist e-commerce dataset. The repository keeps the name it was created with. Everything inside belongs to this project: a Power BI dashboard, the processed data tables behind it, and a methodology report that records every step of the pipeline.

## Files

| File | What it is |
| --- | --- |
| `Dashboard.pbix` | Power BI dashboard, four pages: Home, Customer_Understanding, EPP_Campaign, Health_Beauty_Campaign |
| `Report.pdf` | Ten page methodology report (prepared by Sherif Ayman): raw data inventory, data quality notes, the three business questions, the fact table, the dashboard structure and the known limitations |
| `Data.rar` | Fourteen processed CSV tables exported from the Python pipeline, the data layer the dashboard is built on |

The tables in `Data.rar`: `customer_rfm.csv`, `seller_scorecard_full.csv`, `all_candidate_sellers_316.csv`, `top10_sellers_for_offer.csv`, `category_summary.csv`, `category_revenue_per_seller.csv`, `health_beauty_candidate_sellers.csv`, `health_beauty_customer_list.csv`, `health_beauty_top_products.csv`, `segment_category_top3.csv`, `monthly_sales.csv`, `review_by_category.csv`, `review_by_state.csv` and `fact_sales_master.csv`.

## The three business questions

- **Q1, customer understanding.** RFM segmentation, seasonality, and category and review performance.
- **Q2, zero interest EPP campaign.** A seller scorecard, an eligibility filter, and a shortlist of 10 sellers to approach.
- **Q3, Beleza Saude campaign.** Category economics for Health and Beauty, plus target seller and customer lists.

## What the report states

The Olist data spans September 2016 to September 2018. Cleaning: the geolocation table (1,000,163 rows) was reduced to one average latitude and longitude per zip code prefix, 610 products with no category were labelled unknown, 551 orders had duplicate review records and only the latest was kept, and 775 orders with no items were excluded from revenue.

Segmentation covers 96,096 customers, and 96.9% of them ordered exactly once. The five segments come out as Regular One-Timer 62,479, At Risk / Lost 15,781, New High Value 14,839, Repeat Buyer 2,745 and Loyal 252.

For Q2, 3,095 sellers were filtered to 1,747 with at least 5 reviews and 30 active days, then to 316 that also had an average review score of 4.0 or more, below median orders per day and at least 10 orders. Ten sellers were ranked from those 316.

For Q3, Health and Beauty is the highest revenue category at 1,258,681.34 but ranks ninth on revenue per seller, with 492 sellers already competing in it. 92 sellers were flagged to grow in the category, and 24,615 customers were split into a repeat purchase list (8,678) and a cross sell list (15,937).

The fact table, `fact_sales_master.csv`, is one row per order item, 112,650 rows, and carries the customer, seller and campaign columns so that a single slicer filters every page.

## How to open it

Power BI Desktop for the dashboard, any RAR extractor for `Data.rar`, any PDF reader for the report.
