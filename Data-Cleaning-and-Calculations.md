# 🧼 Data Cleaning & Calculations

## ✅ Cleaning Steps:
- Removed nulls from critical columns (e.g., price, units_sold)
- Converted `sale_date` to datetime format
- Filtered valid categories only

## 📐 Calculated Fields:
- `cost_per_kg` = 70% of `price_per_kg`
- `cost` = `cost_per_kg * units_sold_kg`
- `profit` = `actual revenue - cost`
- `efficiency` = (`units_sold_kg` / `units_shipped_kg`) * 100
- `unsold` = `units_shipped_kg - units_sold_kg`
- `Potential Revenue` = `price_per_kg * units_shipped_kg`
