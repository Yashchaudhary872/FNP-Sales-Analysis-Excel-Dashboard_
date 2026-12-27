# 🎁 FNP Sales Analysis: Interactive Excel Dashboard

An Excel dashboard analysing 1,000 gift orders from 2023 for Ferns and Petals (FNP), covering revenue trends, occasions, products, cities and delivery performance.

![Dashboard](Dashboard.png)

## 📌 Business Problem
FNP delivers gifts for Diwali, Raksha Bandhan, Holi, Valentine’s Day, birthdays and anniversaries. The goal is to find what drives revenue and where the sales strategy and customer experience can improve. See the [full problem statement](Ferns_and_Petals_Sales_Analysis.pdf).

## 📊 Headline KPIs

| Metric | Value |
|---|---|
| Total revenue | ₹35,20,984 |
| Total orders | 1,000 |
| Average order value | ₹3,520.98 |
| Average spend per customer (100 customers) | ₹35,209.84 |
| Average order-to-delivery time | 5.53 days |

## 🔍 Key Insights
- **Seasonality is strong.** August, February, March and November bring in about 71% of annual revenue.
- **Top occasions:** Anniversary (₹6.75L) and Raksha Bandhan (₹6.32L). Diwali is the lowest (₹3.14L).
- **Top categories:** Colors (₹10.06L), Soft Toys (₹7.41L) and Sweets (₹7.34L) make up about 70% of revenue.
- **Top 5 products:** Magnam Set, Quia Gift, Dolores Gift, Harum Pack and Deserunt Box.
- **Top cities by orders (customer’s city):** Imphal (29), Dhanbad (28) and Kavali (27).
- **Peak order hours by revenue:** 7 PM to 9 PM.
- **Quantity does not affect delivery time** (correlation ≈ 0.003).

### Top product by revenue for each occasion

| Occasion | Product | Revenue |
|---|---|---|
| All Occasions | Magnam Set | ₹1,21,905 |
| Anniversary | Dignissimos Pack | ₹90,036 |
| Birthday | Deserunt Box | ₹97,665 |
| Diwali | Aut Box | ₹81,057 |
| Holi | Harum Pack | ₹1,01,556 |
| Raksha Bandhan | Dolores Gift | ₹1,06,624 |
| Valentine’s Day | Eius Gift | ₹85,904 |

## 💡 Recommendations
1. Plan inventory and delivery capacity ahead of the February–March, August and November peaks.
2. Test campaigns and offers in the slow months (January, April–July, September–October, December).
3. Review the Diwali range and promotion, since a major gifting festival is the weakest occasion here.
4. Schedule promotions around the 7–9 PM ordering peak.
5. Investigate the 5.5-day delivery time, which is long for occasion-based gifting.

## 🛠️ Tools and Techniques
Microsoft Excel: Pivot Tables, Pivot Charts, KPI cards, slicers (Occasion) and timelines (Order Date, Delivery Date).

## 🗂️ Dataset

| File | Rows | Contents |
|---|---|---|
| `orders.csv` | 1,000 | Order, delivery, quantity, location, occasion |
| `products.csv` | 70 | Name, category, price, occasion |
| `customers.csv` | 100 | Name, city, gender, contact details |

Relationships: `orders.Customer_ID → customers.Customer_ID` and `orders.Product_ID → products.Product_ID`. Revenue = Quantity × Price (INR).

## ⚠️ Limitations
The data appears to be a synthetic practice dataset (placeholder product names and descriptions), so the insights demonstrate the analysis approach and do not describe FNP’s actual business. It covers revenue only, with no cost or profit data.

## 👤 Author
**Yash Chaudhary**, B.Tech Information Technology, JSS Academy of Technical Education, Noida
📧 chaudharyyash872@gmail.com
