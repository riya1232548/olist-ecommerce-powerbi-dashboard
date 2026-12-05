# Business Insights

**Project:** E-Commerce Sales, Customer & Delivery Analytics (Power BI)
**Dataset:** Olist Brazilian E-Commerce (Kaggle) | **Currency:** R$
**Period analysed:** 1 Jan 2017 to 31 Aug 2018 (the months with real order volume)

All numbers below were calculated from the dataset with the same definitions as the dashboard (valid orders only, revenue = item price + freight, customers counted by `customer_unique_id`, one review per order). Each finding says which dashboard page shows it.

## Key numbers

| Measure | Value |
|---|---|
| Revenue | R$ 15.68M |
| Valid orders | 97,910 |
| Customers | 94,707 |
| Average order value | R$ 160.18 |
| Items sold | 111,752 |
| On-time delivery | 93.21% |
| Average delivery time vs estimate | 12.48 days vs 24.28 days |
| Average review score | 4.09 (77.1% positive) |
| Repeat customer rate | 3.05% |

---

## Finding 1: Revenue is concentrated in a few categories

**Where to see it:** Page 1 (Revenue by Category), Page 2 (Top 10, Revenue Contribution)

**What I saw:**
Health Beauty (R$ 1.43M, 9.1% of revenue), Watches Gifts (R$ 1.29M, 8.3%) and Bed Bath Table (R$ 1.24M, 7.9%) are the top three categories. Together they bring 25.3% of revenue. The top 10 categories bring 62.4%, out of 74 category groups in total (including "Unknown").

**Why it matters:**
Most of the money depends on a small group of categories. A stock problem or a price change in one of them has a large effect on the whole business.

**Recommendation:**
Protect availability and delivery quality in the top 10 categories first. Use them as the main promotion slots and test cross-selling from them into mid-sized categories.

---

## Finding 2: The highest-volume category is not the highest-revenue category

**Where to see it:** Page 2 (Quantity Sold by Category, Top 10 Categories by Revenue)

**What I saw:**
Bed Bath Table sells the most items (11,089) but ranks third in revenue, because its average price is R$ 93.38. Watches Gifts sells only 5,965 items but earns R$ 1.29M, because its average price is R$ 200.31.

**Why it matters:**
Volume and revenue tell different stories. A category with many cheap items needs many orders to earn the same as a category with fewer, higher-priced items.

**Recommendation:**
Promote high-price categories such as Watches Gifts when the goal is revenue per order. Bundle low-price, high-volume items (for example Bed Bath Table) to raise the value of each basket.

---

## Finding 3: Freight is a large share of the price for cheap and bulky items

**Where to see it:** Page 2 (Freight % of Revenue, Product Revenue vs Freight)

**What I saw:**
Freight is 14.25% of total revenue. Among categories with at least 500 orders, it is highest for Electronics (22.8%, average price R$ 57), Office Furniture (20.0%), Furniture Decor (19.1%) and Housewares (18.8%). It is lowest for Watches Gifts (7.7%), Small Appliances (7.8%) and Musical Instruments (8.9%).

**Why it matters:**
When shipping is about one fifth of what the customer pays, the product looks more expensive, which can reduce conversion on low-price items.

**Recommendation:**
Test a free-shipping minimum basket, bundle low-price items, and review carrier rates for furniture and electronics.

---

## Finding 4: Sales and customers depend heavily on three states

**Where to see it:** Page 1 (Sales by State), Page 3 (Customers by State)

**What I saw:**
Sao Paulo brings 37.4% of revenue and 41.9% of customers. Rio de Janeiro (13.4%) and Minas Gerais (11.7%) follow. These three states bring 62.5% of revenue. The next states are far behind: Rio Grande do Sul (5.6%), Parana (5.1%) and Bahia (3.9%).

**Why it matters:**
The business is exposed to the economy and delivery performance of one region. It also means large parts of Brazil are lightly served.

**Recommendation:**
Run targeted campaigns in the next-largest states (Rio Grande do Sul, Parana, Bahia), and check whether delivery speed is limiting growth there (see Finding 9).

---

## Finding 5: Strong growth, a Black Friday spike, and a flat 2018

**Where to see it:** Page 1 (Monthly Revenue, Monthly Orders)

**What I saw:**
Monthly revenue grew from R$ 136,943 in Jan 2017 to R$ 1.17M in Nov 2017, which is the highest month (+53.3% compared with Oct 2017). On 24 Nov 2017 alone there were 1,166 orders, while a typical day in November had about 187. Revenue then fell 26.5% in Dec 2017. Since Jan 2018 it has stayed in a narrow range of R$ 0.98M to R$ 1.16M per month. Revenue for Jan to Aug 2018 was R$ 8.59M, which is 140.4% higher than Jan to Aug 2017 (R$ 3.57M).

**Why it matters:**
The business more than doubled year over year, but monthly growth stopped in 2018. A single sales day can create a large demand and delivery peak (see Finding 8).

**Recommendation:**
Plan stock, staff and carrier capacity well before Black Friday. Look for new growth levers for 2018 (new categories, new regions, more repeat purchases), since monthly revenue is no longer rising.

*Context: 24 Nov 2017 was Black Friday. That date is public knowledge and is not stored in the dataset, so the link to the order spike is an interpretation.*

---

## Finding 6: Credit card dominates payment value

**Where to see it:** Page 1 (Payment Type Distribution)

**What I saw:**
Credit card is 78.5% of payment value (R$ 12.3M of R$ 15.7M). Boleto is 18.0%, voucher 2.2% and debit card 1.4%.

**Why it matters:**
Almost four fifths of the money flows through card payments, so card checkout problems have a large revenue impact. Boleto is the only other meaningful method.

**Recommendation:**
Keep card checkout fast and reliable and promote instalments on high-price items. Review the boleto flow, for example payment reminders, since customers using it may drop off before paying.

---

## Finding 7: Almost all customers buy only once

**Where to see it:** Page 3 (Repeat Customer Rate, Customers by Type, Purchase Frequency, RFM Segments)

**What I saw:**
Only 3.05% of customers (2,885 of 94,707) ordered more than once, and the average is 1.03 orders per customer. Of the customers who ordered at least once: 43,993 are Lost / One-time, 26,770 are Promising New, 21,055 are Big Spenders at Risk, 1,958 are Loyal and only 927 are Champions. By revenue, Big Spenders at Risk bring R$ 6.93M (44.2%), Promising New R$ 4.40M (28.1%), Lost / One-time R$ 3.46M (22.1%), Loyal R$ 0.59M (3.7%) and Champions R$ 0.30M (1.9%).

**Why it matters:**
Growth depends almost entirely on finding new customers. The two groups that bought once and could still return (Promising New and Big Spenders at Risk) are 47,825 customers and 72% of revenue.

*Note: Big Spenders at Risk is defined by high spend (R$ 150 or more), so its large revenue share is partly by design.*

**Recommendation:**
Start a re-engagement programme: a follow-up offer about 30 days after the first order for Promising New customers, and a "we miss you" offer for Big Spenders at Risk. Measure whether the repeat rate rises above 3%.

---

## Finding 8: Delivery is faster than promised on average, but peak periods break it

**Where to see it:** Page 4 (cards, Estimated vs Actual, Delivery Delay Trend, Delay Size)

**What I saw:**
93.21% of delivered orders arrived on time. The average delivery took 12.48 days against an average estimate of 24.28 days. Even so, 6,531 of 96,203 delivered orders were late. On-time performance dropped sharply in three periods: Nov 2017 (87.6%), Feb 2018 (85.9%) and March 2018 (81.0%, the worst month, with 1,328 late orders). In Nov 2017 the average delivery time rose to 15.1 days from 11.7 in Oct, while the estimate stayed at about 23 days. On-time performance recovered to 95.5% in April 2018 and 98.8% in June 2018. Late orders are often very late: 43.8% of them were 8 or more days late (average lateness of late orders: 10.6 days).

**Why it matters:**
The estimate is generous in normal months, but it does not adjust when demand peaks. The delays that do happen are long, which is what damages customer trust (see Finding 10).

**Recommendation:**
Make estimated delivery dates depend on current load, especially around sales events. Set up an early warning on orders that pass the estimate, so that the 8+ day delays can be handled before the customer complains.

---

## Finding 9: Some states are much slower and less reliable

**Where to see it:** Page 4 (On-Time % by State), Page 5 (Satisfaction by State)

**What I saw:**
On-time delivery is lowest in Alagoas (78.5%), Maranhao (82.5%) and Sergipe (84.6%). In Alagoas the average delivery takes 24.5 days. In Sao Paulo it is 95.5% on time with an average of 8.7 days, and Parana reaches 95.9%. The review scores follow the same pattern: Maranhao 3.75, Para 3.85 and Ceara 3.85 are lowest, while Parana 4.18, Sao Paulo 4.17 and Minas Gerais 4.14 are highest. Across the 17 states with at least 500 reviews, on-time delivery and average review score move together (correlation 0.92).

**Why it matters:**
Customers in slower states are both less likely to get their order on time and more likely to rate it poorly. Delivery performance explains much of the difference in satisfaction between regions.

*Note: this shows that the two measures move together, not that one causes the other.*

**Recommendation:**
Review carrier and seller performance in the North-East states (Alagoas, Maranhao, Sergipe, Piaui, Ceara). Show more realistic delivery dates there, and test shipping from sellers closer to those customers.

---

## Finding 10: Late delivery is the clearest driver of bad reviews

**Where to see it:** Page 5 (Delivery Delay vs Review Score, Review Score Distribution, Review Trend)

**What I saw:**
Orders delivered on time or early average 4.29 stars. Orders 1 to 3 days late average 3.29, 4 to 7 days late average 2.10, and 8 or more days late average 1.70. The share of 1-star reviews rises from 6.6% (on time) to 25.1%, 58.6% and 69.8% as the delay grows. Positive reviews (4 or 5 stars) fall from 82.7% to 53.2%, 22.5% and 11.7%. Overall, 57.8% of reviews are 5 stars and 11.5% are 1 star. The monthly review score also dips when deliveries struggle: it was lowest in March 2018 (3.73), in the same period as the weakest delivery months (Feb and March 2018).

**Why it matters:**
Being only 1 to 3 days late already costs about one full star, and longer delays almost guarantee a negative review. Late orders are only 6.7% of the delivered orders that have a review, yet they produce 36.8% of the 1-star reviews. Fixing delivery is the most direct way to protect the rating.

**Recommendation:**
Prioritise preventing delays of 4 or more days, since these are 71.4% of all late orders and carry the worst reviews. Send a proactive message when an order is going to be late, and consider a small apology voucher for orders more than 3 days late.

---

## Finding 11: Satisfaction differs by product category

**Where to see it:** Page 5 (Rating by Category)

**What I saw:**
Among categories with at least 100 orders, the highest ratings are Books General Interest (4.46), Books Technical (4.41), Food Drink (4.38) and Luggage Accessories (4.33). The lowest are Office Furniture (3.63), Fashion Male Clothing (3.73), Audio (3.83) and Construction Tools Safety (3.85).

**Why it matters:**
Low-rated categories hurt the brand and may be linked to product quality, wrong expectations or hard-to-ship items. Office Furniture also has one of the highest freight shares (20.0%, Finding 3).

**Recommendation:**
Read the review comments of Office Furniture, Fashion Male Clothing and Audio to find the main complaints. Review the sellers in these categories and improve product descriptions and size or fit information.

---

## Overall recommendations

1. **Fix delivery first.** It affects reviews, repeat purchases and growth. Focus on peak periods and the North-East states.
2. **Turn first-time buyers into repeat buyers.** The repeat rate is only 3.05%, so even a small improvement is worth a lot.
3. **Reduce dependence on a few categories and one state.** Grow the next largest categories and states.
4. **Lower the freight burden** on cheap and bulky items with bundles, free-shipping thresholds and better carrier rates.
5. **Plan for sales peaks.** Prepare stock, staff and delivery estimates before Black Friday.

## Notes and limits

- The data is from 2016 to 2018. Conditions have changed since then, so these findings describe that period.
- Findings 5, 8, 9 and 10 describe patterns in the data. They do not prove what caused them.
- Bottom 10 categories by revenue have very few orders (for example Security And Services has 2 orders), so they are not used for conclusions.
- Categories rated on Page 5 are limited to those with at least 100 orders. An order with items in two categories counts in both.
- RFM thresholds (180 and 365 days, R$ 75 and R$ 150) are analyst assumptions.
- Review score by delay size covers delivered orders that have a review created in the period.
