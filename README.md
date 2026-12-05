# olist-ecommerce-powerbi-dashboard

# E-Commerce Sales, Customer & Delivery Analytics (Power BI)

An interactive 5-page Power BI dashboard built on about 100,000 real orders from the Olist Brazilian E-Commerce dataset. It answers five business questions about sales, products, customers, delivery and customer satisfaction.

**Tools:** Power BI | DAX | Power Query | Data Modelling | RFM Segmentation
**Period analysed:** Jan 2017 to Aug 2018 | **Currency:** R$ (Brazilian Real)

---

## Business problem

Management of an online marketplace wants to grow revenue, understand its customers, keep deliveries reliable and keep customers satisfied. They need one dashboard to see all of this and make decisions.

| Page | Business question | Decision it supports |
|---|---|---|
| 1. Executive Overview | How is the business performing, and how is it changing over time? | Where to focus the overall strategy |
| 2. Product Performance | Which categories earn the most and the least, and what does freight cost? | What to promote, stock or reprice |
| 3. Customer Insights | Who are our customers, how many come back, and who is most valuable? | Who to target for loyalty and re-engagement |
| 4. Delivery & Operations | Are orders delivered on time, and where are the problems? | Where to fix logistics and delivery promises |
| 5. Customer Satisfaction | How satisfied are customers, and do late deliveries hurt reviews? | How to protect reviews and improve experience |

---

## Dashboard preview

### 1. Executive Overview
![Executive Overview](screenshots/01_executive_overview.png)

### 2. Product Performance
![Product Performance](screenshots/02_product_performance.png)

### 3. Customer Insights and Segmentation
![Customer Insights](screenshots/03_customer_insights.png)

### 4. Delivery and Operations
![Delivery and Operations](screenshots/04_delivery_operations.png)

### 5. Customer Satisfaction
![Customer Satisfaction](screenshots/05_customer_satisfaction.png)

### Drill-through page (Category Detail)
Right-click a category on Page 2 and choose Drill through to see revenue, orders, average price, review score, monthly revenue and top states for that one category.

![Category Detail](screenshots/06_category_detail.png)

---

## Key numbers

| Measure | Value |
|---|---|
| Revenue | R$ 15.68M |
| Valid orders | 97,910 |
| Customers | 94,707 |
| Average order value | R$ 160.18 |
| On-time delivery | 93.21% |
| Average delivery time vs estimate | 12.48 days vs 24.28 days |
| Average review score | 4.09 |
| Repeat customer rate | 3.05% |

---

## Key insights

Full findings with explanations and recommendations: [docs/Business_Insights.md](docs/Business_Insights.md)

1. **Revenue is concentrated.** The top 3 categories (Health Beauty, Watches Gifts, Bed Bath Table) bring 25.3% of revenue, and the top 10 bring 62.4%.
2. **Three states drive the business.** Sao Paulo, Rio de Janeiro and Minas Gerais bring 62.5% of revenue. Sao Paulo alone is 37.4%.
3. **Growth stalled in 2018.** Jan to Aug 2018 revenue was 140.4% higher than the same months of 2017, but monthly revenue has stayed between R$ 0.98M and R$ 1.16M since Jan 2018.
4. **Almost all customers buy once.** Only 3.05% ordered more than once, so growth depends on new customers.
5. **Delivery breaks at peak times.** On-time delivery was 93.21% overall but fell to 87.6% in Nov 2017 and 81.0% in March 2018.
6. **Late delivery destroys reviews.** Orders delivered on time average 4.29 stars. Orders 1 to 3 days late average 3.29, 4 to 7 days late 2.10, and 8 or more days late 1.70.
7. **Some states are much slower.** On-time delivery is only 78.5% in Alagoas and 82.5% in Maranhao, compared with 95.5% in Sao Paulo, and review scores follow the same pattern.
8. **Freight is heavy on cheap items.** Freight is 14.25% of revenue overall but 22.8% in Electronics.

**Main recommendations:** fix delivery first (peak periods and the North-East states), turn first-time buyers into repeat buyers, reduce dependence on a few categories and one state, and lower the freight burden on cheap and bulky items.

---

## What I did

1. **Cleaned the data in Power Query:** fixed data types, removed duplicate reviews (kept one per order), flagged canceled and unavailable orders, translated product categories, labelled missing values, and merged customer data into orders.
2. **Built a relational data model** with a dedicated date table and relationships between Orders, OrderItems, Products, Payments, Reviews, Sellers and a state table.
3. **Wrote DAX measures** for revenue, orders, customers, average order value, month-over-month and year-over-year growth, delivery performance, review scores, and RFM customer segmentation. See [docs/DAX_Measures.md](docs/DAX_Measures.md).
4. **Built a 5-page interactive dashboard** with slicers, cross-filtering, drill-through, custom tooltips, dynamic titles and page navigation.
5. **Validated every KPI** against values calculated separately from the raw CSV files.

### Data model

![Data Model](screenshots/07_data_model.png)

### RFM customer segments

Customers are scored on Recency (last order within 180 days, 365 days, or older), Frequency (one order or more) and Monetary value (R$ 150 or more, R$ 75 or more, or less), then grouped into: Champions, Loyal, Promising New, Big Spenders at Risk, and Lost / One-time.

---

## Assumptions

- **Valid order:** status is not `canceled` and not `unavailable`.
- **Revenue:** item price plus freight, valid orders only.
- **Customers** are counted by `customer_unique_id` (not `customer_id`, which changes on every order).
- **Late order:** delivered date is after the estimated delivery date.
- **Positive review:** score of 4 or 5. One review is kept per order (the latest).
- **Geolocation file not used.** It is incomplete (about 500K rows covering only 7 states), so maps and charts use state, not zip code.
- **Analysis period:** Jan 2017 to Aug 2018, because 2016 and Sep to Oct 2018 have very few orders.
- **RFM cut-offs** (180 and 365 days, R$ 75 and R$ 150) are analyst choices based on this dataset.

---

## Repository contents

```
olist-ecommerce-powerbi-dashboard/
  README.md
  Olist_Ecommerce_Dashboard.pbix     Power BI file (open with Power BI Desktop)
  screenshots/                       Dashboard and data model images
  docs/
    DAX_Measures.md                  Every DAX measure explained
    Business_Insights.md             Findings and recommendations
    Business_Questions_and_Chart_Guide.pdf
  theme/
    olist_theme.json                 Dashboard colour theme
```

## How to open the dashboard

1. Download `Olist_Ecommerce_Dashboard.pbix` from this repository.
2. Open it with **Power BI Desktop** (free, Windows).
3. To use the theme: **View > Themes > Browse for themes**, then choose `theme/olist_theme.json`.

## Dataset

[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) on Kaggle. The raw data is not included in this repository. Please check the dataset's license on Kaggle and credit Olist if you reuse it.

## Author

**[RIYA RAY]** | Data Analyst
LinkedIn: [https://www.linkedin.com/in/riya-ray-55aa44313/]
