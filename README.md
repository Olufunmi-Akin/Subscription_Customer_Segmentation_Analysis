# Customer Segmentation & Subscription Analysis: F.M Services

**Tools Used:** Microsoft Excel • SQL • Microsoft Power BI • GitHub 

### Project Objective 
The primary objective of this project is to analyze customer data from *F.M Services* to uncover insights into subscriber behavior, plan adoption, and regional trends. This analysis identifies key drivers of customer retention, subscription cancellations, and plan profitability to support data-driven strategies that enhance customer satisfaction and maximize recurring revenue.

### Data Source & Structure
The dataset was provided by the Service Department of F.M Services and includes: 

* *Customer Identifiers & Demographics:* CustomerID, CustomerName, Region, Age Group
* *Subscription Details:* SubscriptionType, SubscriptionStart, SubscriptionEnd, Canceled (Active vs. Canceled status)
* *Financials:* Revenue associated with each subscription
  
### Tools Used

* *Microsoft Excel:* Data cleaning, duplicate removal, and exploratory pivot table analysis  ([Download Cleaned Dataset](https://www.microsoft.com/en-ng/))
* *SQL:* Cohort querying, tenure calculations, and segmentation aggregations
* *Microsoft Power BI:* Interactive dashboard development with dynamic slicers
* *GitHub:* Version control and portfolio documentation

### Key Business Goals

* *Subscription Patterns:* Evaluated adoption across regions and subscription tiers to identify the most and least popular plans.
* *Customer Retention & Churn:* Investigated subscription cancellation rates to pinpoint high-risk segments.
* *Subscription Duration:* Calculated average subscriber tenure to measure customer loyalty and satisfaction.
* *Revenue Performance:* Analyzed total revenue contribution by plan type and region to highlight top growth drivers.
* *Regional Distribution:* Mapped active customer counts across regions to identify high-performing and underserved markets.

### Methodology

1. *Data Cleaning & Preparation:* Removed duplicate records and standardized date and status fields in Excel to ensure data accuracy.
2. *Exploratory Data Analysis:* Built pivot tables in Excel and visual breakdowns in Power BI to uncover early trends across plans and regions.
3. *SQL Analysis:* Executed targeted SQL queries to measure churn windows, customer tenure, and regional revenue performance.

### Key Deliverables

#### A. Excel Exploratory Reports ([Download Pivot Table Report](https://onedrive.live.com/personal/281b96814f584b5c/_layouts/15/doc.aspx?resid=845e85eb-85f5-409c-a830-3496c8d93a31&cid=281b96814f584b5c&wdOrigin=MARKETING.FREE.GO-TO-EXCEL%2CAPPHOME-WEB.FILEBROWSER.RECENT&wdPreviousSession=c3b51228-c0e6-46b7-af95-0618f2293007&wdPreviousSessionSrc=AppHomeWeb&ct=1730741765374))
* Subscription adoption patterns across tiers and regions
* Average subscription duration and customer lifetime value (CLV) estimation
* Churn breakdown and regional performance summaries

#### B. SQL Queries

```sql

-- 1. Retrieve the total number of customers from each region
SELECT Region, COUNT(CustomerID) AS TotalCustomers 
FROM CapstoneCustomerData 
GROUP BY Region;

-- 2. Find the most popular subscription type by number of customers
SELECT SubscriptionType, COUNT(CustomerID) AS CustomerCount 
FROM CapstoneCustomerData 
GROUP BY SubscriptionType 
ORDER BY CustomerCount DESC;

-- 3. Find customers who canceled their subscription within 6 months (180 days)
SELECT CustomerID, SubscriptionType, SubscriptionStart, SubscriptionEnd 
FROM CapstoneCustomerData 
WHERE SubscriptionEnd IS NOT NULL 
  AND DATEDIFF(SubscriptionEnd, SubscriptionStart) <= 180;

-- 4. Calculate the average subscription duration (in days) across customers
SELECT AVG(DATEDIFF(SubscriptionEnd, SubscriptionStart)) AS AverageSubscriptionDuration 
FROM CapstoneCustomerData;

-- 5. Find loyal customers with subscriptions longer than 12 months (365 days)
SELECT CustomerID, SubscriptionType, SubscriptionStart, SubscriptionEnd 
FROM CapstoneCustomerData 
WHERE DATEDIFF(SubscriptionEnd, SubscriptionStart) > 365;

-- 6. Calculate total revenue by subscription type
SELECT SubscriptionType, SUM(Revenue) AS TotalRevenue 
FROM CapstoneCustomerData 
GROUP BY SubscriptionType;

-- 7. Find the top 3 regions by subscription cancellations
SELECT Region, COUNT(CustomerID) AS CanceledSubscriptions 
FROM CapstoneCustomerData 
WHERE Canceled = 'Yes' -- (Update to match your exact column value, e.g., 1 or 'True')
GROUP BY Region 
ORDER BY CanceledSubscriptions DESC 
LIMIT 3;

-- 8. Find the total number of active and canceled subscriptions
SELECT Canceled, COUNT(CustomerID) AS TotalSubscriptions 
FROM CapstoneCustomerData 
GROUP BY Canceled; 

```

#### C. Interactive Power BI Dashboard

* Visualizes subscription counts, regional trends, revenue breakdowns, and customer segmentation.
* Includes interactive slicers for dynamic filtering by **Region**, **Subscription Type**, and **Subscription Status**.

* **Subscription & Customer Breakdown Visuals**

![image](https://github.com/user-attachments/assets/a6511cf2-70a6-4240-b8c1-d2bc5e3de409)

![image](https://github.com/user-attachments/assets/5161b16b-094e-497a-b201-0ca34c31030e)

![image](https://github.com/user-attachments/assets/72819719-bb4f-4df8-8a8c-38729dd059d1)

![image](https://github.com/user-attachments/assets/f3f0351b-af9c-49fd-aec0-823dcc02c477)

![image](https://github.com/user-attachments/assets/981e8611-90ff-49b7-a7b9-c4d73b5eb966)

![image](https://github.com/user-attachments/assets/c17a6d8f-8bce-4827-b312-b31762f661f3)

* **DASHBOARD HIGHLIGHT KEY VISUALS**

![image](https://github.com/user-attachments/assets/6134e805-12ad-498a-bc68-9fe0b611e0af)

### Key Findings

* *Subscription Patterns:* The *Basic* subscription tier is the most popular plan, reflecting strong customer preference and entry-level appeal.
* *Subscription Duration:* The average subscription tenure is *365.35 days (~1 year)*, demonstrating solid baseline customer loyalty rather than immediate short-term drop-off.
* *Customer Retention & Churn:* Subscribers staying beyond 12 months represent a smaller but highly loyal core segment prime for upselling and loyalty rewards.
* *Revenue Distribution:* The *Basic* plan drives the largest share of total revenue due to high subscriber volume, while higher-tier plans present underutilized growth potential.
* *Regional Insights:* The *East region* leads in active subscriptions and revenue contribution, signaling strong market penetration compared to lower-performing regions.

#### Actionable Recommendations

1. *Strengthen Early Onboarding & Retention:* Introduce structured onboarding touchpoints during the first 90–180 days to reduce early cancellations, and launch loyalty incentives for subscribers crossing the 12-month mark.
2. *Targeted Regional Campaigns:* Deploy localized promotions in underperforming or high-churn regions while replicating successful acquisition strategies from the *East region*.
3. *Tier Optimization & Upselling:* Review pricing and feature packaging for non-Basic plans based on cancellation feedback, and run targeted upsell campaigns to convert long-term Basic subscribers into higher tiers.

#### Conclusion

This analysis equips F.M Services with a clear view of subscriber behavior, regional strengths, and retention opportunities, providing an actionable roadmap to reduce churn, optimize plan performance, and drive sustainable recurring revenue.
