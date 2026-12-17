# Brazilian E-Commerce Data Analysis | Excel

## Project Overview

This project analyzes Brazilian e-commerce data to understand sales performance, customer behavior, product and category performance, payment preferences, and delivery operations.

The analysis was developed using Microsoft Excel, Power Query, the Excel Data Model, Pivot Tables, DAX measures, and interactive dashboards.

The main objective was to transform the raw datasets into structured information, explore business questions, identify patterns, and translate the findings into practical recommendations.

## Dataset Description

The project uses 9 related datasets describing different parts of an e-commerce marketplace:

- Customers
- Orders
- Order Items
- Payments
- Reviews
- Products
- Sellers
- Geolocation
- Product Category Translation

Together, these datasets contain information about customer locations, orders, purchased items, payment methods, sellers, product categories, delivery dates, and customer reviews.

The dataset represents historical marketplace activity in Brazil. The findings in this project describe the period covered by the supplied data and should not be interpreted as the platform's current performance.

## Tools & Technologies

- Microsoft Excel
- Power Query
- Excel Data Model / Power Pivot
- Pivot Tables
- DAX Measures
- Excel Charts
- Interactive Slicers
- Data Cleaning and Transformation
- Business Analysis and Data Visualization

## Data Preparation & Modeling

The preparation process included:

- Importing the 9 CSV files into Power Query.
- Renaming tables to make them easier to work with.
- Reviewing column data types, including text, numeric, date, and time fields.
- Checking missing, blank, invalid, and unusual values before deciding how to handle them.
- Replacing invalid negative values in the product photo quantity field with null values.
- Cleaning city and state text fields using `Trim` and `Clean`.
- Reviewing the difference between `customer_id` and `customer_unique_id`. The first identifies the customer record associated with an order, while the second is used to identify the actual customer across orders.
- Creating three calculated columns in the Orders table:
  - `Processing Time`: the time between order purchase and order approval.
  - `Delivery Time`: the time between order purchase and delivery to the customer.
  - `Delay Days`: the difference between the actual delivery date and the estimated delivery date.
- Loading the prepared queries as connections and adding them to the Excel Data Model.
- Building relationships between the tables using their relevant IDs.

The Geolocation table contains multiple records for some postal-code prefixes. For that reason, the postal-code prefix should not automatically be treated as a unique key when creating relationships.

## Data Model & Relationships

The Excel Data Model connects the main business tables through their shared identifiers. The model supports analysis across orders, customers, products, sellers, payments, and reviews.

Main relationships include:

- Customers to Orders using `customer_id`.
- Orders to Order Items using `order_id`.
- Orders to Payments using `order_id`.
- Orders to Reviews using `order_id`.
- Products to Order Items using `product_id`.
- Sellers to Order Items using `seller_id`.
- Product Category Translation to Products using `product_category_name`.

The `customer_id` relationship between Customers and Orders is one-to-one in the supplied dataset, while `customer_unique_id` is used for customer-level analysis and repeat-purchase investigation.

## Analysis & Dashboard Development

The workbook contains three main interactive dashboard sections. Each page focuses on a different business area and uses Pivot Tables, charts, KPI cards, and slicers to make the analysis easier to explore.

### 1. Sales Analysis

The Sales Dashboard includes:

- Total Sales
- Total Orders
- Average Order Value
- Total Shipping Cost
- Sales trends by year and quarter
- Sales by payment method
- Sales distribution by state
- Slicers for order year and payment type

### 2. Customer Analysis

The Customers Dashboard includes:

- Total Unique Customers
- Orders per Customer
- Revenue per Customer
- Customer distribution by city
- Average review score by state
- Monthly order trends
- A state slicer for exploring customer-related results by location

### 3. Product Analysis

The Products Dashboard includes:

- Total Products
- Average Product Price
- Average Review Score
- Sales by Product Category
- Top-performing product categories
- A product-category slicer for exploring category performance

The dashboards are designed to help users compare results and explore the data from different perspectives. Slicer connections should be tested in Excel to confirm that each filter affects the intended Pivot Tables and charts.

## Key Business Insights

The analysis highlighted several patterns across the marketplace. These findings are descriptive and should be considered together with the dataset's coverage and limitations.

### Sales & Geographic Performance

- São Paulo is the leading state by sales, with a clear gap between its sales and those of the next states. Rio de Janeiro and Minas Gerais follow among the leading states.
- The concentration of sales in a small group of states suggests that geographic performance should be monitored separately rather than relying only on the overall sales figure.
- Sales change across quarters. Period comparisons need to account for the fact that the first and last years in the dataset do not cover full calendar years.
- Shipping costs represent a meaningful share of product sales. This makes shipping cost an important metric to review by state, seller, and order characteristics.

### Payment Behavior

- Credit cards represent the largest share of total payment value, at approximately 78.3% in the aggregation of the original payment data.
- Boleto is the second-largest payment method by payment value, at approximately 17.9%. Debit cards and vouchers account for much smaller shares.
- The strong share of credit-card payments makes it important to monitor the payment experience and keep alternative payment methods available.
- Payment value and product sales are different measures. Payment records can include multiple payment entries for an order, while product sales are calculated from item prices. They should not be treated as interchangeable.

### Customer Behavior

- The dataset contains 99,441 orders and 96,096 unique customers.
- The average number of orders per unique customer is close to one. This indicates an opportunity to investigate repeat purchasing and customer retention.
- São Paulo is also the leading city in the Top 10 customer-city view, followed by Rio de Janeiro. This is consistent with the strong sales position of São Paulo at the state level.
- The overall review score provides a useful summary, but it can hide differences between sellers, product categories, and locations. Lower-rated reviews should be examined separately.

### Product & Category Performance

- Health & Beauty is the leading category by sales value in the Top 10 category analysis. Watches & Gifts and Bed, Bath & Table are also among the leading categories.
- The Top 10 product categories account for approximately 62.4% of total product sales. This indicates that a relatively small group of categories contributes a substantial share of sales.
- Revenue and quantity should be compared together. A category with the highest sales value is not necessarily the category with the highest number of items sold.
- Average item price adds another perspective when comparing categories, helping distinguish between high-volume categories and categories with higher-value items.
- High sales do not automatically mean high profitability. The available dataset does not include product purchase costs or full operating expenses.

### Delivery & Customer Satisfaction

- Delivery time varies across orders, so both the average and median delivery time are useful when reviewing delivery performance.
- The average delivery time is higher than the median in the calculated delivery-time analysis, suggesting that some longer deliveries pull the average upward.
- Delivery delay should be compared by state and seller to identify where delays occur more frequently.
- Comparing delivery performance with review scores can help investigate whether late deliveries are associated with lower customer satisfaction. This relationship should be tested rather than assumed.

## Business Recommendations

Based on the patterns identified in the analysis, the following actions are worth investigating:

1. **Improve customer retention:** Explore targeted campaigns and customer follow-up strategies to encourage repeat purchases.
2. **Monitor geographic concentration:** Track sales and customer activity in São Paulo while investigating opportunities and operational differences in other states.
3. **Maintain payment flexibility:** Continue monitoring the credit-card payment experience while keeping alternative payment methods accessible.
4. **Support product availability:** Monitor stock availability in high-performing categories, while comparing sales value, quantity, and average item price before making inventory decisions.
5. **Review shipping performance:** Compare shipping costs and delivery delays by state and seller to identify potential areas for logistics improvement.
6. **Investigate low reviews:** Examine lower-rated reviews alongside seller, category, and delivery information to identify recurring customer-experience issues.
7. **Evaluate sellers using multiple measures:** Compare sales, order volume, delivery performance, shipping costs, and customer reviews rather than relying on sales value alone.

These recommendations are opportunities for further investigation. Operational or financial decisions should be validated with additional information where needed.


## Important Notes & Limitations

- Sales values are calculated from product item prices and do not include shipping unless a metric explicitly adds shipping cost.
- Payment values and product sales are different business measures and should not be compared as if they were the same.
- The dataset is historical. Its results describe only the period covered by the supplied files.
- Some dashboard tables show Top 10 cities, Top 10 categories, or a limited number of states. Their displayed totals do not represent the full dataset.
- Monthly order charts that combine the same month across multiple years are useful for viewing monthly distribution, but they do not show year-over-year changes. A Year-Month analysis is needed for that comparison.
- Missing dates can be expected for orders that did not reach a particular stage. Null values should be interpreted using order status before being treated as errors.
- The Geolocation table contains repeated postal-code prefixes, so the prefix is not a unique identifier in that table.
- The dataset does not provide product purchase costs or complete operating expenses. Therefore, net profit and product profitability cannot be calculated accurately from the available fields.
- Payment-method percentages should be calculated from the original payment values and checked against the Pivot Table filters and aggregation settings.

## Skills Demonstrated

Data Cleaning | Data Preparation | Power Query | Excel Data Model | Data Modeling | DAX | Pivot Tables | Dashboard Development | Interactive Slicers | Data Visualization | Business Analysis | KPI Design | Analytical Thinking

## Project Objective

The goal of this project was not only to clean data and build dashboards, but also to understand how the marketplace performs, identify patterns and potential business issues, and use the findings to support better business decisions.
