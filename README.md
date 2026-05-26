# 📊 SQL Data Analysis — Project 3
> DecodeLabs Industrial Training | Batch 2026

## 🎯 Objective
Use SQL queries to extract business insights from an e-commerce orders dataset.

## 🗄️ Dataset
| Detail | Info |
|---|---|
| File | `orders.csv` |
| Rows | 1,200 |
| Columns | 14 |
| Tool | MySQL |

**Key Columns:** `OrderID`, `Product`, `Quantity`, `TotalPrice`, `OrderStatus`, `PaymentMethod`, `ReferralSource`, `CouponCode`

## 🛠️ Skills Used
- `SELECT`, `WHERE`, `ORDER BY`
- `GROUP BY`, `HAVING`
- Aggregations: `COUNT`, `SUM`, `AVG`

## 📝 Queries Covered
| # | Topic |
|---|---|
| Q1 | Filter orders by Status |
| Q2 | Orders with TotalPrice > 2000 |
| Q3 | Filter by Payment Method |
| Q4 | Sort by TotalPrice descending |
| Q5 | Multi-condition filtering |
| Q6 | Filter + Sort with CouponCode |
| Q7 | Count orders per Product |
| Q8 | Total Revenue per Product |
| Q9 | Average order value per Payment Method |
| Q10 | Orders count per Referral Source |
| Q11 | Products with Revenue > 50,000 |
| Q12 | Order Status with count > 240 |

## 🚀 How to Run
```sql
CREATE DATABASE decodelabs;
USE decodelabs;
-- Create orders table and import orders.csv
-- Then run queries from Project3_SQL.sql
```

## 📁 Files
```
├── README.md
├── Project3_SQL.sql
├── orders.csv
└── screenshots/
```

## 👤 Mehran
**DecodeLabs Trainee — Batch 2026**
