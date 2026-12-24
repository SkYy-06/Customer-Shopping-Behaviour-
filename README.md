# Customer Shopping Behavior Analysis

End-to-end analysis of 3,900 retail purchases using **Python**, **PostgreSQL** and **Power BI** to study spending patterns, customer segments, product preferences and subscription behavior.

![Customer Behavior Dashboard](https://github.com/SkYy-06/Customer-Shopping-Behaviour-/blob/main/dashboard.png?raw=true)

## Dataset

- 3,900 rows and 18 columns
- Demographics: age, gender, location, subscription status
- Purchases: item, category, amount, season, size, color
- Behavior: discounts, previous purchases, purchase frequency, review rating, shipping type
- 37 missing values in `Review Rating`

## Workflow

**1. Data preparation (Python, pandas)**
- Explored the data with `df.info()` and `df.describe()`
- Filled missing review ratings with the median of each product category
- Renamed columns to snake_case
- Created `age_group` and `purchase_frequency_days`
- Dropped `promo_code_used` as redundant with `discount_applied`
- Loaded the cleaned data into PostgreSQL

**2. Business analysis (SQL)**

| Question | Finding |
|---|---|
| Revenue by gender | Male $157,890, female $75,191 |
| Discount users spending above average | 839 purchases |
| Top-rated products | Gloves (3.86), Sandals (3.84), Boots (3.82), Hat (3.80), Skirt (3.78) |
| Standard vs. Express shipping (avg. spend) | $58.46 vs. $60.48 |
| Subscribers vs. non-subscribers (avg. spend) | $59.49 vs. $59.87 |
| Most discounted products | Hat (50%), Sneakers (49.66%), Coat (49.07%), Sweater (48.17%), Pants (47.37%) |
| Customer segments | Loyal 3,116, Returning 701, New 83 |
| Top products per category | Jewelry, Blouse, Sandals, Jacket |
| Subscribers among customers with >5 purchases | 958 of 3,476 (about 28%) |
| Revenue by age group | Young Adult $62,143, Middle-aged $59,197, Adult $55,978, Senior $55,763 |

**3. Dashboard (Power BI)**

Shows customer count, average purchase amount, average review rating, subscription split, and revenue and sales by category and age group. Filters: subscription status, gender, category and shipping type.

## Key Insights

- Male customers generate about 68% of revenue.
- Only 27% of customers subscribe, and their average spend is about the same as non-subscribers.
- Repeat buyers subscribe at nearly the same rate (28%) as customers overall (27%).
- About 80% of customers fall in the Loyal segment.

## Recommendations

- **Subscriptions:** test exclusive benefits and measure whether they raise spend or retention.
- **Loyalty:** reward Returning customers to move them into the Loyal segment.
- **Discounts:** review heavily discounted products for margin impact.
- **Marketing:** feature top-rated and best-selling products, and target high-revenue age groups and express-shipping users.

## Repository Contents

| File | Description |
|---|---|
| `customer_behavior_dashboard_.pbix` | Power BI dashboard |
| `Customer_Shopping_Behavior_Analysis.pdf` | Project report |
| `images/dashboard.png` | Dashboard preview |

## How to View

Open the `.pbix` file in [Power BI Desktop](https://powerbi.microsoft.com/desktop/).

## Author

**Aakash Divakar**: [LinkedIn](https://linkedin.com/in/aakashdivakar) · [GitHub](https://github.com/SkYy-06)
