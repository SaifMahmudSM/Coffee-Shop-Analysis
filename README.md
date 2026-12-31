# Coffee-Shop-Analysis

SQL analysis of **149,116 coffee shop transactions** (January–June 2023) across three stores, answering 19 business questions.

## 📌 Key Findings

- Total revenue was about **698.8K** from **214,470 units** sold
- **Coffee** was the top category, about **39%** of revenue
- Monthly sales grew from **81.7K** (January) to **166.5K** (June)
- **8–10 AM** were the busiest hours
- **Hell's Kitchen** had the highest sales; all three stores were close

## 🛠️ Tools & Skills

MySQL · Aggregate functions · GROUP BY · HAVING · CASE WHEN · Date & time functions

## 📂 Files

| File | Description |
|---|---|
| [`coffee_shop_analysis.sql`](coffee_shop_analysis.sql) | All queries |
| [`Coffee_Shop_SQL_Analysis.pdf`](Coffee_Shop_SQL_Analysis.pdf) | Visual report |

## 🔍 Questions, Queries & Results

Long results show only the first rows.

### 1. What are the total sales, transactions and units sold?

```sql
SELECT
  ROUND(SUM(transaction_qty * unit_price), 0)
    AS total_revenue,
  COUNT(transaction_id) AS total_orders,
  SUM(transaction_qty) AS quantity_sold
FROM sales;
```

**Result:**

| total_revenue | total_orders | quantity_sold |
|---|---|---|
| 698812 | 149116 | 214470 |

### 2. What is the total revenue, and which categories drive it?

```sql
SELECT
  product_category,
  ROUND(SUM(transaction_qty * unit_price), 0)
    AS total_revenue
FROM sales
GROUP BY 1
ORDER BY 2 DESC;
```

**Result:**

| product_category | total_revenue |
|---|---|
| Coffee | 269952 |
| Tea | 196406 |
| Bakery | 82316 |
| Drinking Chocolate | 72416 |
| Coffee beans | 40085 |
| Branded | 13607 |
| Loose Tea | 11214 |
| Flavours | 8409 |
| Packaged Chocolate | 4408 |

### 3. Which products and categories sell the most?

```sql
SELECT
  product_category,
  product_type,
  SUM(transaction_qty) AS quantity_sold
FROM sales
GROUP BY 1, 2
ORDER BY 3 DESC;
```

**Result:**

| product_category | product_type | quantity_sold |
|---|---|---|
| Tea | Brewed Chai tea | 26250 |
| Coffee | Gourmet brewed… | 25973 |
| Coffee | Barista Espresso | 24943 |
| Tea | Brewed Black tea | 17462 |
| Drinking Chocolate | Hot chocolate | 17457 |
| Tea | Brewed herbal t… | 17328 |
| Coffee | Organic brewed… | 13012 |
| Coffee | Drip coffee | 12891 |
| Coffee | Premium brewed… | 12431 |
| Bakery | Scone | 10465 |

### 4. What are the top 3 selling products?

```sql
SELECT
  product_type,
  SUM(transaction_qty) AS quantity_sold,
  COUNT(*) AS total_orders
FROM sales
GROUP BY 1
ORDER BY 2 DESC
LIMIT 3;
```

**Result:**

| product_type | quantity_sold | total_orders |
|---|---|---|
| Brewed Chai tea | 26250 | 17183 |
| Gourmet brewed coffee | 25973 | 16912 |
| Barista Espresso | 24943 | 16403 |

### 5. Which stores generate the highest sales?

```sql
SELECT
  store_location,
  ROUND(SUM(transaction_qty * unit_price), 2)
    AS total_sales
FROM sales
GROUP BY 1
ORDER BY 2 DESC;
```

**Result:**

| store_location | total_sales |
|---|---|
| Hell's Kitchen | 236511.17 |
| Astoria | 232243.91 |
| Lower Manhattan | 230057.25 |

### 6. How does category performance vary by store location?

```sql
SELECT
  store_location,
  product_category,
  SUM(transaction_qty) AS quantity_sold,
  ROUND(SUM(transaction_qty * unit_price), 0)
    AS total_revenue
FROM sales
GROUP BY 1, 2
ORDER BY 1, 2;
```

**Result:**

| store_location | product_category | quantity_sold | total_revenue |
|---|---|---|---|
| Astoria | Bakery | 7496 | 26600 |
| Astoria | Branded | 279 | 5457 |
| Astoria | Coffee | 29655 | 89744 |
| Astoria | Coffee beans | 502 | 10219 |
| Astoria | Drinking Chocolate | 6351 | 26335 |
| Astoria | Flavours | 2206 | 1765 |
| Astoria | Loose Tea | 344 | 3194 |
| Astoria | Packaged Chocolate | 110 | 1090 |
| Astoria | Tea | 24048 | 67840 |
| Hell's Kitchen | Bakery | 7678 | 27387 |
| Hell's Kitchen | Branded | 119 | 1942 |
| Hell's Kitchen | Coffee | 30220 | 91223 |
| Hell's Kitchen | Coffee beans | 790 | 18635 |
| Hell's Kitchen | Drinking Chocolate | 5672 | 23586 |
| Hell's Kitchen | Flavours | 3596 | 2877 |

### 7. Which categories earn the most within each store?

```sql
SELECT
  store_location,
  product_category,
  ROUND(SUM(transaction_qty * unit_price), 0)
    AS total_revenue
FROM sales
GROUP BY 1, 2
ORDER BY 1, 3 DESC;
```

**Result:**

| store_location | product_category | total_revenue |
|---|---|---|
| Astoria | Coffee | 89744 |
| Astoria | Tea | 67840 |
| Astoria | Bakery | 26600 |
| Astoria | Drinking Chocolate | 26335 |
| Astoria | Coffee beans | 10219 |
| Astoria | Branded | 5457 |
| Astoria | Loose Tea | 3194 |
| Astoria | Flavours | 1765 |
| Astoria | Packaged Chocolate | 1090 |
| Hell's Kitchen | Coffee | 91223 |

### 8. How popular are Coffee, Tea and Bakery at each store?

```sql
SELECT
  store_location,
  COUNT(CASE WHEN product_category = 'Coffee'
        THEN 1 END) AS coffee_sold,
  COUNT(CASE WHEN product_category = 'Tea'
        THEN 1 END) AS tea_sold,
  COUNT(CASE WHEN product_category = 'Bakery'
        THEN 1 END) AS bakery_sold
FROM sales
GROUP BY 1
ORDER BY 1;
```

**Result:**

| store_location | coffee_sold | tea_sold | bakery_sold |
|---|---|---|---|
| Astoria | 20025 | 16260 | 7289 |
| Hell's Kitchen | 20187 | 15277 | 7617 |
| Lower Manhattan | 18204 | 13912 | 7890 |

> Note: these columns count transactions, not units.

### 9. Which hours are customers buying?

```sql
SELECT
  HOUR(transaction_time) AS hours,
  SUM(transaction_qty) AS quantity_sold,
  COUNT(DISTINCT transaction_id) AS total_orders
FROM sales
GROUP BY 1
ORDER BY 2 DESC;
```

**Result:**

| hours | quantity_sold | total_orders |
|---|---|---|
| 10 | 26713 | 18545 |
| 9 | 25370 | 17764 |
| 8 | 25197 | 17654 |
| 7 | 19449 | 13428 |
| 11 | 14035 | 9766 |
| 15 | 12923 | 8979 |
| 14 | 12907 | 8933 |
| 16 | 12881 | 9093 |
| 17 | 12700 | 8745 |
| 12 | 12690 | 8708 |

### 10. Which day of the week performs best?

```sql
SELECT
  DAYNAME(transaction_date) AS day_name,
  COUNT(DISTINCT transaction_id) AS total_orders
FROM sales
GROUP BY 1
ORDER BY 2 DESC;
```

**Result:**

| day_name | total_orders |
|---|---|
| Friday | 21701 |
| Thursday | 21654 |
| Monday | 21643 |
| Wednesday | 21310 |
| Tuesday | 21202 |
| Sunday | 21096 |
| Saturday | 20510 |

### 11. What is the average transaction value per store?

```sql
SELECT
  store_location,
  ROUND(AVG(transaction_qty * unit_price), 2)
    AS avg_transaction_value
FROM sales
GROUP BY 1
ORDER BY 2 DESC;
```

**Result:**

| store_location | avg_transaction_value |
|---|---|
| Lower Manhattan | 4.81 |
| Hell's Kitchen | 4.66 |
| Astoria | 4.59 |

### 12. How do sales trend month over month?

```sql
SELECT
  DATE_FORMAT(transaction_date, '%Y-%M') AS `Year_Month`,
  ROUND(SUM(transaction_qty * unit_price), 0)
    AS total_sales
FROM sales
GROUP BY 1
ORDER BY MIN(transaction_date);
```

**Result:**

| Year_Month | total_sales |
|---|---|
| 2023-January | 81678 |
| 2023-February | 76145 |
| 2023-March | 98835 |
| 2023-April | 118941 |
| 2023-May | 156728 |
| 2023-June | 166486 |

### 13. Which categories led in January 2023?

```sql
SELECT
  product_category,
  COUNT(*) AS number_of_transactions
FROM sales
WHERE transaction_date >= '2023-01-01'
  AND transaction_date < '2023-02-01'
GROUP BY 1
ORDER BY 2 DESC
LIMIT 5;
```

**Result:**

| product_category | number_of_transactions |
|---|---|
| Coffee | 6791 |
| Tea | 5258 |
| Bakery | 2643 |
| Drinking Chocolate | 1333 |
| Flavours | 776 |

### 14. Which categories had more than 5,000 transactions in January 2023?

```sql
SELECT
  product_category,
  COUNT(*) AS number_of_transactions
FROM sales
WHERE transaction_date >= '2023-01-01'
  AND transaction_date < '2023-02-01'
GROUP BY 1
HAVING COUNT(*) > 5000
ORDER BY 2 DESC
LIMIT 5;
```

**Result:**

| product_category | number_of_transactions |
|---|---|
| Coffee | 6791 |
| Tea | 5258 |

### 15. How do low, medium and premium priced products compare?

```sql
SELECT
  CASE
    WHEN unit_price < 5 THEN 'Low'
    WHEN unit_price BETWEEN 5 AND 15 THEN 'Medium'
    ELSE 'Premium'
  END AS price_category,
  SUM(transaction_qty) AS quantity_sold,
  ROUND(SUM(transaction_qty * unit_price), 0)
    AS total_revenue
FROM sales
GROUP BY 1
ORDER BY 1;
```

**Result:**

| price_category | quantity_sold | total_revenue |
|---|---|---|
| Low | 210154 | 629414 |
| Medium | 2709 | 28918 |
| Premium | 1607 | 40480 |

### 16. How many total sales records are there?

```sql
SELECT
  COUNT(DISTINCT transaction_id) AS total_sales
FROM sales;
```

**Result:**

| total_sales |
|---|
| 149116 |

### 17. Who made purchases during February 2023?

```sql
SELECT *
FROM sales
WHERE transaction_date >= '2023-02-01'
  AND transaction_date < '2023-03-01';
```

**Result:**

| transaction_id | transaction_date | transaction_time | transaction_qty | store_id |
|---|---|---|---|---|
| 17344 | 2023-02-01 | 07:07:09 | 2 | 5 |
| 17345 | 2023-02-01 | 07:09:09 | 1 | 5 |
| 17346 | 2023-02-01 | 07:15:02 | 1 | 5 |
| 17347 | 2023-02-01 | 07:18:04 | 1 | 5 |
| 17348 | 2023-02-01 | 07:22:41 | 1 | 5 |
| 17349 | 2023-02-01 | 07:24:20 | 1 | 5 |
| 17350 | 2023-02-01 | 07:25:39 | 2 | 5 |
| 17351 | 2023-02-01 | 07:27:26 | 2 | 5 |

| store_location | product_id | unit_price | product_category |
|---|---|---|---|
| Lower Manhattan | 59 | 4.5 | Drinking Chocolate |
| Lower Manhattan | 49 | 3 | Tea |
| Lower Manhattan | 34 | 2.45 | Coffee |
| Lower Manhattan | 44 | 2.5 | Tea |
| Lower Manhattan | 40 | 3.75 | Coffee |
| Lower Manhattan | 53 | 3 | Tea |
| Lower Manhattan | 47 | 3 | Tea |
| Lower Manhattan | 53 | 3 | Tea |

### 18. How many unique product categories are there?

```sql
SELECT
  COUNT(DISTINCT product_category)
    AS product_categories
FROM sales;
```

**Result:**

| product_categories |
|---|
| 9 |

### 19. How many transactions per product category?

```sql
SELECT
  product_category,
  COUNT(DISTINCT transaction_id) AS total_orders
FROM sales
GROUP BY 1
ORDER BY 2 DESC;
```

**Result:**

| product_category | total_orders |
|---|---|
| Coffee | 58416 |
| Tea | 45449 |
| Bakery | 22796 |
| Drinking Chocolate | 11468 |
| Flavours | 6790 |
| Coffee beans | 1753 |
| Loose Tea | 1210 |
| Branded | 747 |
| Packaged Chocolate | 487 |

## 👤 Author

**Saif Mahmud**  
[LinkedIn](https://www.linkedin.com/in/saifmahmudsm/) · [GitHub](https://github.com/SaifMahmudSM)
