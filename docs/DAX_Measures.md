# DAX Measures

**Project:** E-Commerce Sales, Customer & Delivery Analytics (Power BI)
**Dataset:** Olist Brazilian E-Commerce (Kaggle) | **Currency:** R$ | **Main period:** Jan 2017 to Aug 2018

This file documents every DAX measure, calculated table and calculated column used in the dashboard.

## Definitions used everywhere

- **Valid order:** order status is not `canceled` and not `unavailable` (column `Orders[Is Valid Order]`).
- **Revenue:** item price + freight value, valid orders only (`OrderItems[Line Revenue]`).
- **Customer:** one real person, counted by `customer_unique_id` (not `customer_id`, which changes on every order).
- **Delivered order:** status is `delivered` and a delivered date exists.
- **Late order:** delivered date is after the estimated delivery date (compared by date, not by time).
- **Positive review:** review score of 4 or 5. One review is kept per order (the latest).

## Model tables referenced

| Table | Role |
|---|---|
| Orders | One row per order (customer and delivery columns merged in) |
| OrderItems | One row per item sold (main fact table) |
| Products | Product ID and English category |
| Payments | One row per payment |
| Reviews | One review per order |
| Sellers | One row per seller |
| StateNames | State code, state name, map location |
| DimDate | Date table, marked as the date table |
| Customer RFM | One row per customer with R, F, M scores and segment |
| CustomerType | Helper table with two rows: New, Returning |
| _Measures | Holds all measures |

> **Naming tip:** the formulas below use the table names `Orders` and `Products`. If your Model view shows different names (for example `Merge1` or `Merge2`), right-click the table in the Data pane, choose **Rename**, and use the names above. Power BI updates every formula automatically.

---

# Calculated tables

## DimDate

**Formula:**

```dax
DimDate =
ADDCOLUMNS(
    CALENDAR(DATE(2016,1,1), DATE(2018,12,31)),
    "Year", YEAR([Date]),
    "Quarter", "Q" & QUARTER([Date]),
    "Month Number", MONTH([Date]),
    "Month Name", FORMAT([Date], "MMM"),
    "Year-Month", FORMAT([Date], "yyyy-MM"),
    "Day Name", FORMAT([Date], "ddd"),
    "Weekday Number", WEEKDAY([Date], 2)
)
```

**Meaning:**
A continuous calendar from 2016 to 2018. Time-intelligence measures (previous month, year over year) need a full date table. It is marked as the date table and related to `Orders[Purchase Date]`. `Month Name` is sorted by `Month Number`.

## Customer RFM

**Formula:**

```dax
Customer RFM =
FILTER(
    ADDCOLUMNS(
        VALUES(Orders[customer_unique_id]),
        "Last Purchase Date",
            CALCULATE(MAX(Orders[Purchase Date]), Orders[Is Valid Order] = TRUE()),
        "Frequency",
            CALCULATE(DISTINCTCOUNT(Orders[order_id]), Orders[Is Valid Order] = TRUE()),
        "Monetary",
            CALCULATE(SUM(OrderItems[Line Revenue]), Orders[Is Valid Order] = TRUE())
    ),
    [Frequency] > 0
)
```

**Meaning:**
One row per customer with the date of their last valid order, how many valid orders they made (Frequency), and how much they spent (Monetary). Customers with no valid order are removed. It is related to `Orders[customer_unique_id]` (one to many, single direction).

## CustomerType

**Formula:**
Created with **Home > Enter data**: one column `Type` with two rows, `New` and `Returning`. It is not connected to any other table.

**Meaning:**
A helper table that lets the "Customers by Type" donut show New and Returning customers as two slices.

---

# Calculated columns (in Customer RFM)

## Recency Days

**Formula:**

```dax
Recency Days =
DATEDIFF('Customer RFM'[Last Purchase Date], CALCULATE(MAX(Orders[Purchase Date]), ALL(Orders)), DAY)
```

**Meaning:**
Number of days between the customer's last order and the newest order date in the whole dataset. Smaller means the customer bought more recently.

## R Score

**Formula:**

```dax
R Score =
SWITCH(TRUE(), [Recency Days] <= 180, 3, [Recency Days] <= 365, 2, 1)
```

**Meaning:**
Recency score. 3 = last order within 180 days, 2 = within 365 days, 1 = older. The cut-offs are analyst assumptions.

## F Score

**Formula:**

```dax
F Score =
IF([Frequency] >= 2, 2, 1)
```

**Meaning:**
Frequency score. 2 = two or more orders, 1 = one order. Only two levels are used because about 97% of customers ordered once.

## M Score

**Formula:**

```dax
M Score =
SWITCH(TRUE(), [Monetary] >= 150, 3, [Monetary] >= 75, 2, 1)
```

**Meaning:**
Spending score. 3 = R$150 or more, 2 = R$75 or more, 1 = less. The cut-offs are rounded from the top and middle third of customer spend in this dataset.

## Customer Segment

**Formula:**

```dax
Customer Segment =
SWITCH(
    TRUE(),
    [F Score] >= 2 && [R Score] = 3, "Champions",
    [F Score] >= 2, "Loyal",
    [R Score] = 3, "Promising New",
    [M Score] = 3, "Big Spenders at Risk",
    "Lost / One-time"
)
```

**Meaning:**
Puts each customer in one group. The rules are applied from top to bottom and the first true rule wins.
Champions = repeat buyer and recent. Loyal = repeat buyer, not recent. Promising New = one order, recent. Big Spenders at Risk = one order, not recent, high spend. Lost / One-time = everyone else.

## Frequency Bucket

**Formula:**

```dax
Frequency Bucket =
SWITCH(TRUE(), [Frequency] = 1, "1 order", [Frequency] = 2, "2 orders", "3+ orders")
```

**Meaning:**
Groups customers by number of orders for the Purchase Frequency chart.

---

# Columns created in Power Query (Orders table)

| Column | Formula (Power Query M) | Meaning |
|---|---|---|
| Purchase Date | `Date.From([order_purchase_timestamp])` | Purchase date without time. Links to DimDate. |
| Is Valid Order | `not List.Contains({"canceled","unavailable"}, [order_status])` | TRUE when the order counts as a real sale. |
| Delivery Days | `if [order_delivered_customer_date] = null then null else Duration.Days(Date.From([order_delivered_customer_date]) - Date.From([order_purchase_timestamp]))` | Days from purchase to delivery. |
| Estimated Days | `Duration.Days(Date.From([order_estimated_delivery_date]) - Date.From([order_purchase_timestamp]))` | Days promised to the customer. |
| Delay Days | `if [order_delivered_customer_date] = null then null else Duration.Days(Date.From([order_delivered_customer_date]) - Date.From([order_estimated_delivery_date]))` | Positive = days late. Zero or negative = on time or early. |
| Delivery Status | `if [order_status] <> "delivered" or [order_delivered_customer_date] = null then "Not Delivered" else if [Delay Days] > 0 then "Late" else "On Time"` | On Time, Late, or Not Delivered. |
| Delay Bucket | `if [Delivery Status] = "Not Delivered" then "Not Delivered" else if [Delay Days] <= 0 then "On Time / Early" else if [Delay Days] <= 3 then "1-3 Days Late" else if [Delay Days] <= 7 then "4-7 Days Late" else "8+ Days Late"` | Size of the delay, for charts. |
| Delay Bucket Order | `if [Delivery Status] = "Not Delivered" then 0 else if [Delay Days] <= 0 then 1 else if [Delay Days] <= 3 then 2 else if [Delay Days] <= 7 then 3 else 4` | Sort order for Delay Bucket. |

Other columns: `OrderItems[Line Revenue] = [price] + [freight_value]`, `Reviews[Review Month] = Date.ToText([review_creation_date], "yyyy-MM")`, and `Products[Category]` (English category name, with "Unknown" for missing).

---

# Measures: Sales

## Total Revenue

**Formula:**

```dax
Total Revenue =
CALCULATE(SUM(OrderItems[Line Revenue]), Orders[Is Valid Order] = TRUE())
```

**Meaning:**
Total money from item price plus freight on valid orders. This is the headline revenue number.

## Product Revenue

**Formula:**

```dax
Product Revenue =
CALCULATE(SUM(OrderItems[price]), Orders[Is Valid Order] = TRUE())
```

**Meaning:**
Revenue from the product price only, without freight.

## Freight Cost

**Formula:**

```dax
Freight Cost =
CALCULATE(SUM(OrderItems[freight_value]), Orders[Is Valid Order] = TRUE())
```

**Meaning:**
Total shipping charged on valid orders.

## Total Orders

**Formula:**

```dax
Total Orders =
CALCULATE(DISTINCTCOUNT(Orders[order_id]), Orders[Is Valid Order] = TRUE())
```

**Meaning:**
Number of valid orders. It counts orders, not items, because one order can contain several items.

## Total Customers

**Formula:**

```dax
Total Customers =
CALCULATE(DISTINCTCOUNT(Orders[customer_unique_id]), Orders[Is Valid Order] = TRUE())
```

**Meaning:**
Number of real people who placed a valid order. `customer_unique_id` is used because `customer_id` is new on every order.

## Total Products Sold

**Formula:**

```dax
Total Products Sold =
CALCULATE(COUNTROWS(OrderItems), Orders[Is Valid Order] = TRUE())
```

**Meaning:**
Number of items sold (one row in OrderItems is one item) on valid orders.

## Average Order Value

**Formula:**

```dax
Average Order Value =
DIVIDE([Total Revenue], [Total Orders], 0)
```

**Meaning:**
Average money per order. Higher means customers spend more each time they buy.

## Average Product Price

**Formula:**

```dax
Average Product Price =
CALCULATE(AVERAGE(OrderItems[price]), Orders[Is Valid Order] = TRUE())
```

**Meaning:**
Average price of one item sold (without freight).

## Freight % of Revenue

**Formula:**

```dax
Freight % of Revenue =
DIVIDE([Freight Cost], [Total Revenue], 0)
```

**Meaning:**
Share of revenue that comes from freight. A high value means shipping is a big part of what the customer pays.

## Revenue % of Total

**Formula:**

```dax
Revenue % of Total =
DIVIDE([Total Revenue], CALCULATE([Total Revenue], ALLSELECTED()), 0)
```

**Meaning:**
Each item's share of the revenue currently selected (for example, a category's share of total revenue). Used in the treemap.

## Orders (All Statuses)

**Formula:**

```dax
Orders (All Statuses) =
COUNTROWS(Orders)
```

**Meaning:**
Count of all orders including canceled and unavailable. Used in the Orders by Shipping Status chart, so it is bigger than Total Orders.

## Payment Value

**Formula:**

```dax
Payment Value =
SUM(Payments[payment_value])
```

**Meaning:**
Total money paid, by payment method. It measures payment value, not the number of orders.

---

# Measures: Time intelligence

These need a month or year from DimDate on the chart, for example `DimDate[Year-Month]`.

## Previous Month Revenue

**Formula:**

```dax
Previous Month Revenue =
CALCULATE([Total Revenue], DATEADD(DimDate[Date], -1, MONTH))
```

**Meaning:**
Revenue of the month before the one shown.

## Revenue Growth % (MoM)

**Formula:**

```dax
Revenue Growth % (MoM) =
DIVIDE([Total Revenue] - [Previous Month Revenue], [Previous Month Revenue])
```

**Meaning:**
Month-over-month growth: (this month minus last month) divided by last month. The first month has no previous month, so it is blank.

## Previous Year Revenue

**Formula:**

```dax
Previous Year Revenue =
CALCULATE([Total Revenue], SAMEPERIODLASTYEAR(DimDate[Date]))
```

**Meaning:**
Revenue of the same period one year earlier.

## Revenue Growth % (YoY)

**Formula:**

```dax
Revenue Growth % (YoY) =
DIVIDE([Total Revenue] - [Previous Year Revenue], [Previous Year Revenue])
```

**Meaning:**
Year-over-year growth. It is only meaningful for 2018 compared with 2017, because 2016 has very little data.

---

# Measures: Delivery

## Delivered Orders

**Formula:**

```dax
Delivered Orders =
CALCULATE(COUNTROWS(Orders), Orders[Delivery Status] IN {"On Time", "Late"})
```

**Meaning:**
Orders that were actually delivered (status delivered with a delivered date). This is the base for the delivery percentages.

## Delayed Orders

**Formula:**

```dax
Delayed Orders =
CALCULATE(COUNTROWS(Orders), Orders[Delivery Status] = "Late")
```

**Meaning:**
Delivered orders that arrived after the estimated date.

## On-Time Delivery %

**Formula:**

```dax
On-Time Delivery % =
DIVIDE([Delivered Orders] - [Delayed Orders], [Delivered Orders], 0)
```

**Meaning:**
Share of delivered orders that arrived on or before the estimated date. The main delivery KPI.

## Average Delivery Time (Days)

**Formula:**

```dax
Average Delivery Time (Days) =
CALCULATE(AVERAGE(Orders[Delivery Days]), Orders[Delivery Status] IN {"On Time", "Late"})
```

**Meaning:**
Average number of days from purchase to delivery, on delivered orders.

## Average Estimated Delivery Time (Days)

**Formula:**

```dax
Average Estimated Delivery Time (Days) =
CALCULATE(AVERAGE(Orders[Estimated Days]), Orders[Delivery Status] IN {"On Time", "Late"})
```

**Meaning:**
Average number of days the customer was promised. Compare it with Average Delivery Time.

## Average Delay (Days, late orders only)

**Formula:**

```dax
Average Delay (Days, late orders only) =
CALCULATE(AVERAGE(Orders[Delay Days]), Orders[Delivery Status] = "Late")
```

**Meaning:**
Among late orders only, the average number of days they were late.

---

# Measures: Reviews

## Total Reviews

**Formula:**

```dax
Total Reviews =
COUNTROWS(Reviews)
```

**Meaning:**
Number of reviews after keeping one review per order.

## Average Review Score

**Formula:**

```dax
Average Review Score =
AVERAGE(Reviews[review_score])
```

**Meaning:**
Average of the 1 to 5 star scores.

## Positive Review %

**Formula:**

```dax
Positive Review % =
DIVIDE(CALCULATE(COUNTROWS(Reviews), Reviews[review_score] >= 4), [Total Reviews], 0)
```

**Meaning:**
Share of reviews with 4 or 5 stars.

---

# Measures: Customers

## Returning Customers

**Formula:**

```dax
Returning Customers =
CALCULATE([Total Customers], FILTER('Customer RFM', 'Customer RFM'[Frequency] > 1))
```

**Meaning:**
Customers with two or more valid orders in the whole dataset.

## New Customers

**Formula:**

```dax
New Customers =
[Total Customers] - [Returning Customers]
```

**Meaning:**
Customers with exactly one valid order.

## Repeat Customer Rate

**Formula:**

```dax
Repeat Customer Rate =
DIVIDE([Returning Customers], [Total Customers], 0)
```

**Meaning:**
Share of customers who came back for a second order. A low value means growth depends on new customers.

## Average Orders per Customer

**Formula:**

```dax
Average Orders per Customer =
DIVIDE([Total Orders], [Total Customers], 0)
```

**Meaning:**
Orders per person. A value close to 1 means most people ordered only once.

## Customers by Type

**Formula:**

```dax
Customers by Type =
SWITCH(
    SELECTEDVALUE(CustomerType[Type]),
    "New", [New Customers],
    "Returning", [Returning Customers]
)
```

**Meaning:**
Returns the New or Returning customer count for each slice of the donut chart. Used with the `CustomerType[Type]` field.

---

# Measures: Dynamic titles

## Title - Sales Overview

**Formula:**

```dax
Title - Sales Overview =
"Sales Overview | " & SELECTEDVALUE(StateNames[State Name], "All States")
    & " | " & SELECTEDVALUE(Products[Category], "All Categories")
```

**Meaning:**
A page title that shows the selected state and category, or "All States" and "All Categories" when nothing is selected.

## Title - Category Revenue

**Formula:**

```dax
Title - Category Revenue =
"Revenue by Product Category (" & FORMAT([Total Revenue], "R$ #,##0") & ")"
```

**Meaning:**
A chart title that includes the current total revenue.

## Title - Category Detail

**Formula:**

```dax
Title - Category Detail =
"Category Detail: " & SELECTEDVALUE(Products[Category], "All Categories")
```

**Meaning:**
Shows which category the drill-through page is about.

---

# Validation values

These values were calculated separately from the CSV files to check the DAX. Your dashboard cards should match them.

## No filters (all dates)

| Measure | Value |
|---|---|
| Total Orders | 98,207 |
| Total Customers | 94,990 |
| Total Revenue | R$ 15,735,527.03 |
| Product Revenue | R$ 13,494,400.74 |
| Freight Cost | R$ 2,241,126.29 |
| Total Products Sold | 112,101 |
| Average Order Value | R$ 160.23 |
| Delivered Orders | 96,470 |
| Delayed Orders | 6,534 |
| On-Time Delivery % | 93.23% |
| Total Reviews | 98,673 |
| Returning Customers | 2,888 (3.04%) |

## Date filter Jan 2017 to Aug 2018 (as shown on the dashboard)

| Measure | Value |
|---|---|
| Total Orders | 97,910 |
| Total Customers | 94,707 |
| Total Revenue | R$ 15,683,707 |
| Average Order Value | R$ 160.18 |
| Total Products Sold | 111,752 |
| Delivered Orders | 96,203 |
| Average Delivery Time | 12.48 days |
| Average Estimated Delivery Time | 24.28 days |
| On-Time Delivery % | 93.21% |
| Delayed Orders | 6,531 |
| Returning Customers | 2,885 (3.05%) |
