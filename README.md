# Amazon India Sales Dashboard

**Student:** Madheshwaran S | **Tool used:** Power BI Desktop

## 1. Project overview
This project is a management dashboard for Manoj, who has to present it to his manager Ravi. Ravi is not from a technical background, so I kept the dashboard simple, with clear KPIs, plain charts and a short headline on every page. It answers how the business is performing and which products, order statuses, payment methods, fulfilment types and states are bringing in the business.

## 2. Dataset
- 10,000 orders and 13 columns (order, product, price, discount, sales, profit, payment, fulfilment, status, state).
- Date range: 1 January 2024 to 30 August 2026. 2026 is only a partial year (8 months).
- The brief asked for four sections, and I built one page for each:
  1. Overall sales and profit performance (with a monthly trend)
  2. Category and product performance (with the Top 10 products)
  3. Order status and revenue loss (returns and cancellations)
  4. Payment, fulfilment and state performance
- I added a fifth page, **Insights**, which uses the Key Influencers visual to check what drives cancellations and returns.

## 3. Data preparation
- **Checks done:** no missing values, no duplicate Order IDs, and no wrong data types except dates. I also checked that Total Sales = Quantity x Unit Price x (1 - Discount) for every row, and it matched.
- **Fixes:** Order_Date was loaded as text, so I converted it to a Date type. Total Sales, Profit and Discount were also text, so I changed them to decimal numbers. The original dataset in `data/` is untouched.
- **Fields I created:** a Date table (Year, Month, Month Year) linked to Order_Date, plus measures such as Net Sales, Lost Revenue, Return Rate % and Cancellation Rate %.
- **How I treated cancelled and returned orders:** these orders have zero profit, but their sales are still counted in Total Sales. So I show three numbers side by side: Total Sales (gross), Net Sales (only Delivered + Shipped orders) and Lost Revenue (Returned + Cancelled). This way the real revenue picture is not hidden.

## 4. KPI definitions
- **Total Sales** = SUM of Total_Sales_INR
- **Total Profit** = SUM of Profit_INR
- **Total Orders** = DISTINCT COUNT of Order_ID
- **Total Units** = SUM of Quantity
- **Average Order Value** = Total Sales / Total Orders
- **Profit Margin %** = Total Profit / Total Sales
- **Net Sales** = Total Sales for orders with status Delivered or Shipped
- **Lost Revenue** = Total Sales for orders with status Returned or Cancelled
- **Return Rate %** = Returned Orders / Total Orders
- **Cancellation Rate %** = Cancelled Orders / Total Orders

All KPI cards are linked to the data through DAX measures, so they change when the year slicer is used. I compared every total with a direct sum of the source columns, and they match.

## 5. Dashboard preview
The dashboard has 5 pages. The full report is also available as `screenshots/dashboard.pdf`.

**Page 1: Overview**
![Overview](dashboard.png)

**Page 2: Category and Product Performance**
![Products](page2.png)

**Page 3: Order Status and Revenue Loss**
![Orders](page3.png)

**Page 4: Payment, Fulfilment and State Performance**
![Payment and States](page4.png)

**Page 5: Insights (Key Influencers)**
![Insights](page5.png)

## 6. Key findings
1. **Sales are flat across full years, but 2026 is growing.** Total sales are ₹15.58 Cr and profit is ₹3.32 Cr (21.3% margin). 2024 (₹5.70 Cr) and 2025 (₹5.74 Cr) are almost the same. Comparing the same months (Jan to Aug), 2026 is up 7.5% over 2025. July 2026 was the best month at ₹64.4 lakh.
2. **The business depends on Electronics.** Electronics & Mobiles is only 30% of the orders but brings 79% of the sales. Just five products (Laptop Backpack, Power Bank, 5G Smartphone, Wireless Earbuds and Smartwatch) make up that share, and every other product is far behind.
3. **About 10% of sales is lost.** Returned and cancelled orders cost ₹1.56 Cr in sales and earn zero profit. The return rate is 4.9% and the cancellation rate is 5.0%. This is also why the margin is 21.3% on total sales but 23.7% on Net Sales (₹14.01 Cr).
4. **A few states and channels carry the business.** Maharashtra, Karnataka and Delhi together give 49% of sales, while Rajasthan and Kerala give only 4.2% each. UPI brings about 50% of the sales and Amazon (FBA) fulfils 69% of the sales.
5. **Profit margin is almost the same everywhere.** It stays around 21% across all categories, payment methods, fulfilment types and states, so profit simply follows sales volume.

I also used the Key Influencers visual. It found that Seller Flex orders are 1.3x more likely to be cancelled (6.3% vs 4.6% for FBA), and Apparel is 1.2x more likely. These effects are small. For returns it found no meaningful driver, so returns look evenly spread across the business.

## 7. Recommendations
1. **Protect the five Electronics products and grow Home & Kitchen.** Since a few products carry 79% of sales, a stock shortage or supply problem on them would hurt badly. Home & Kitchen is the second-largest category (₹1.80 Cr, 11.5%) with the same margin of about 21%, so growing it reduces the risk without losing profit.
2. **Reduce cancellations and returns, starting with Seller Flex.** Lost orders cost ₹1.56 Cr every period, and even recovering one-tenth of it would give about ₹15.6 lakh. Seller Flex cancels 6.3% of its orders compared to 4.6% for FBA, so reviewing its stock and dispatch process is a good first step.
3. **Test growth in smaller states such as Rajasthan and Kerala.** They give only 4.2% of sales each against 19% for Maharashtra, so local offers or faster delivery there could add sales without depending only on the top three states.

## 8. How to use the dashboard
- **Year slicer** (2024, 2025, 2026) filters all KPIs and charts, and it works across every page.
- **Page navigator buttons** at the top move between the five pages.
- **Click any bar, state or category** to cross-filter the other charts on that page. Click it again to clear.
- On the Insights page, the dropdown on the Key Influencers visual switches between Cancelled and Returned.

## 9. Limitations
- 2026 has only 8 months of data, so full-year comparisons with 2024 and 2025 are not possible.
- The data has only 10 states and no customer details, so I could not do customer-level analysis such as repeat buyers.
- Profit margin barely changes across categories, payments and states, so the dashboard cannot show which segment is more profitable per rupee of sales.
- The Key Influencers results show small differences. They are signals to monitor, not proof of cause.
