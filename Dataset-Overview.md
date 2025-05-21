# 📁 Dataset Overview

This dataset contains agricultural product sales data, including pricing, shipment volumes, and profitability metrics.

## 🧾 Columns Description:

| Column Name              | Description |
|--------------------------|-------------|
| `product_id`             | Unique product identifier |
| `product_name`           | Name of the agricultural product |
| `category`               | Product category (e.g., grains, fruits) |
| `price_per_kg(company)`  | Selling price per kilogram |
| `units_shipped_kg`       | Quantity shipped to market |
| `units_sold_kg`          | Quantity actually sold |
| `units_on_hand_kg`       | Remaining unsold inventory |
| `sale_date`              | Date of the transaction |
| `supplier`               | Supplier name |
| `farm_location`          | Origin of the product |
| `Actual revenue`         | Total revenue generated |
| `cost_per_kg`            | Cost of production (assumed 70% of price) |
| `cost`                   | Total cost = cost_per_kg * units_sold_kg |
| `profit`                 | Profit = actual revenue - cost |
| `efficiency`             | % of units sold vs. shipped |
| `unsold`                 | Shipped - sold units |
| `Potential Revenue`      | price_per_kg * units_shipped_kg |
