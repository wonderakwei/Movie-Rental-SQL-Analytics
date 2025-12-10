````markdown
# 🎬 Movie Rental SQL Analytics Platform (Sakila Database)

> Real-world SQL analytics project built on the **Sakila Movie Rental Database**, simulating day-to-day reporting and analytical requests from a business environment.

---

## 📌 Project Overview

This project demonstrates how SQL is used in a production-like analytics environment for a movie rental company.  
It focuses on **querying**, **analyzing**, and **reporting** insights that management might request — including customer performance, store revenues, film popularity, and category trends.

The project showcases practical SQL skills used by:
- Data Analysts  
- BI Developers  
- Data Engineers  

Core areas covered:
- Joins & Relationships  
- Aggregations & Analytics  
- CTEs & Subqueries  
- Window Functions  
- Stored Procedures & Triggers  

---

## 🗄️ Database Structure

The **Sakila Database** models a movie rental business and includes:

| Entity | Description |
|---------|-------------|
| `film`, `actor`, `category`, `language` | Film metadata and classification |
| `customer`, `rental`, `payment` | Customer transactions and payments |
| `store`, `staff`, `inventory` | Store operations and film inventory |
| `city`, `country`, `address` | Geographic data |

---

## 🟢Exploring and Filtering Data

### 1️⃣ List 10 Films

```sql
SELECT film_id, title, release_year, rental_rate
FROM film
LIMIT 10;
````

![Query 1 Result](images/query_result_1.png)

---

### 2️⃣ Filter Films by Rating

```sql
SELECT title, rating
FROM film
WHERE rating = 'PG-13';
```

![Query 2 Result](images/query_result_2.png)

---

### 3️⃣ Sort Films by Rental Rate

```sql
SELECT title, rental_rate
FROM film
ORDER BY rental_rate DESC;
```

![Query 3 Result](images/query_result_3.png)

---

### 4️⃣ Customers in a Specific City

```sql
SELECT first_name, last_name
FROM customer c
JOIN address a USING(address_id)
JOIN city ci USING(city_id)
WHERE ci.city = 'San Diego';
```

![Query 4 Result](images/query_result_4.png)

---

## 🟡 Intermediate SQL — Business-Level Aggregations

### 5️⃣ Film Count per Category

```sql
SELECT c.name AS category, COUNT(*) AS film_count
FROM film f
JOIN film_category fc USING(film_id)
JOIN category c USING(category_id)
GROUP BY c.name
ORDER BY film_count DESC;
```

![Query 5 Result](images/query_result_5.png)

---

### 6️⃣ Revenue per Store

```sql
SELECT st.store_id, SUM(p.amount) AS total_revenue
FROM payment p
JOIN rental r USING(rental_id)
JOIN inventory i USING(inventory_id)
JOIN store st USING(store_id)
GROUP BY st.store_id;
```

![Query 6 Result](images/query_result_6.png)

---

### 7️⃣ Actors Featured in More Than 20 Films

```sql
SELECT a.first_name, a.last_name, COUNT(*) AS film_count
FROM actor a
JOIN film_actor fa USING(actor_id)
GROUP BY actor_id
HAVING COUNT(*) > 20
ORDER BY film_count DESC;
```

![Query 7 Result](images/query_result_7.png)

---

## 🔵 Advanced SQL — Analytics & Reporting

### 8️⃣ Top 10 Most Rented Films

```sql
WITH film_rentals AS (
    SELECT f.title, COUNT(*) AS rentals
    FROM rental r
    JOIN inventory i USING(inventory_id)
    JOIN film f USING(film_id)
    GROUP BY f.film_id
)
SELECT *
FROM film_rentals
ORDER BY rentals DESC
LIMIT 10;
```

![Query 8 Result](images/query_result_8.png)

---

### 9️⃣ Rank Customers by Total Spend

```sql
SELECT 
    c.customer_id,
    c.first_name,
    c.last_name,
    SUM(p.amount) AS total_spend,
    RANK() OVER (ORDER BY SUM(p.amount) DESC) AS spend_rank
FROM customer c
JOIN payment p USING(customer_id)
GROUP BY c.customer_id;
```

![Query 9 Result](images/query_result_9.png)

---

### 🔟 Monthly Revenue Trend

```sql
SELECT 
    DATE_TRUNC('month', payment_date) AS month,
    SUM(amount) AS revenue
FROM payment
GROUP BY 1
ORDER BY month;
```

![Query 10 Result](images/query_result_10.png)

---


### 11️⃣ Trigger: Update Customer Timestamp

```sql
CREATE TRIGGER update_customer_timestamp
BEFORE UPDATE ON customer
FOR EACH ROW
SET NEW.last_update = NOW();
```

![Query 11 Result](images/query_result_11.png)

---

### 12️⃣ Stored Procedure: Get Rentals for a Customer

```sql
DELIMITER //
CREATE PROCEDURE GetCustomerRentals(IN cust_id INT)
BEGIN
    SELECT f.title, r.rental_date, r.return_date
    FROM rental r
    JOIN inventory i USING(inventory_id)
    JOIN film f USING(film_id)
    WHERE r.customer_id = cust_id;
END //
DELIMITER ;
```

![Query 12 Result](images/query_result_12.png)

---

## 🚀 Use Cases

### 🧾 1. Customer Lifetime Value (CLV)

```sql
SELECT customer_id, COUNT(*) AS rentals, SUM(amount) AS total_spend
FROM payment
GROUP BY customer_id;
```

![CLV Result](images/project_clv.png)

---

### 🎥 2. Film Recommendation Insights

Uses `film_category`, `rental`, and `film_actor` tables to:

* Identify top-performing categories
* Track popular films and top actors

![Recommendation Result](images/project_recommendation.png)

---

### 🏪 3. Store Performance Dashboard

KPIs:

* Total revenue per store
* Number of rentals per store
* Average rental rate

![Store Dashboard](images/project_store_dashboard.png)


```
