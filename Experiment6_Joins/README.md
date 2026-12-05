# Experiment 6: Joins

## AIM
To study and implement different types of joins.

## THEORY

SQL Joins are used to combine records from two or more tables based on a related column.

### 1. INNER JOIN
Returns records with matching values in both tables.

**Syntax:**
```sql
SELECT columns
FROM table1
INNER JOIN table2
ON table1.column = table2.column;
```

### 2. LEFT JOIN
Returns all records from the left table, and matched records from the right.

**Syntax:**

```sql
SELECT columns
FROM table1
LEFT JOIN table2
ON table1.column = table2.column;
```
### 3. RIGHT JOIN
Returns all records from the right table, and matched records from the left.

**Syntax:**

```sql
SELECT columns
FROM table1
RIGHT JOIN table2
ON table1.column = table2.column;
```
### 4. FULL OUTER JOIN
Returns all records when there is a match in either left or right table.

**Syntax:**

```sql
SELECT columns
FROM table1
FULL OUTER JOIN table2
ON table1.column = table2.column;
```

**Question 1**
--
<img width="1489" height="271" alt="image" src="https://github.com/user-attachments/assets/02eae5c0-d32b-457b-83d8-19a1e6e0295c" />


```sql
SELECT s.name
FROM salesman s
LEFT JOIN customer c
ON s.salesman_id = c.salesman_id
WHERE c.city = 'New York';
```

**Output:**

<img width="485" height="356" alt="image" src="https://github.com/user-attachments/assets/ac7464d9-9ad0-491c-baeb-03fb049b2510" />


**Question 2**
---
<img width="1740" height="499" alt="image" src="https://github.com/user-attachments/assets/06b50822-9300-4e60-96f4-d9c768dd2786" />


```sql
SELECT
    p.*
FROM patients p
INNER JOIN test_results tr
    ON p.patient_id = tr.patient_id
WHERE tr.test_name IN ('Blood Test', 'Blood Pressure')
  AND tr.result NOT LIKE '%Normal%';
```

**Output:**

<img width="1726" height="331" alt="image" src="https://github.com/user-attachments/assets/28690939-0f27-4716-a208-34c684fa4294" />


**Question 3**
---
<img width="1386" height="841" alt="image" src="https://github.com/user-attachments/assets/e6d980e9-3316-4128-ba39-514632a2f8ea" />


```sql
SELECT 
    c.cust_name, 
    c.city, 
    o.ord_no, 
    o.ord_date, 
    o.purch_amt AS "Order Amount"
FROM 
    customer c
LEFT JOIN 
    orders o 
ON 
    c.customer_id = o.customer_id
ORDER BY 
    o.ord_date ASC;


```

**Output:**

<img width="1301" height="875" alt="image" src="https://github.com/user-attachments/assets/e43b6812-a9c6-4828-badd-426656476a6d" />

**Question 4**
---
<img width="1286" height="659" alt="image" src="https://github.com/user-attachments/assets/e4f5809c-689d-4a42-912c-578febd51592" />

```sql
SELECT 
    c.cust_name, 
    c.city, 
    c.grade, 
    s.name AS "Salesman", 
    s.city
FROM 
    customer c
JOIN 
    salesman s ON c.salesman_id = s.salesman_id
WHERE 
    c.grade < 300
ORDER BY 
    c.customer_id ASC;

```

**Output:**

<img width="1067" height="500" alt="image" src="https://github.com/user-attachments/assets/fbb0366d-6f76-4319-b0ee-827684817438" />


**Question 5**
---
<img width="1264" height="801" alt="image" src="https://github.com/user-attachments/assets/e83cef2f-0cb1-49fb-83e9-43d8f10b7d57" />


```sql
SELECT
    o.ord_no,
    o.purch_amt,
    o.ord_date,
    c.cust_name,
    c.city AS customer_city,
    c.grade,
    s.name AS salesman_name,
    s.city AS salesman_city,
    s.commission
FROM orders o
JOIN customer c
    ON o.customer_id = c.customer_id
JOIN salesman s
    ON o.salesman_id = s.salesman_id;
```

**Output:**

<img width="1494" height="694" alt="image" src="https://github.com/user-attachments/assets/82d68c66-5751-4c81-b46d-bb5847c53ab9" />


**Question 6**
<img width="1400" height="796" alt="image" src="https://github.com/user-attachments/assets/0a268908-3b5a-43fc-9025-69f4ac7b9524" />


```sql
SELECT
    o.ord_no,
    o.ord_date,
    o.purch_amt,
    c.cust_name AS "Customer Name",
    c.grade,
    s.name AS "Salesman",
    s.commission
FROM orders o
JOIN customer c
    ON o.customer_id = c.customer_id
JOIN salesman s
    ON o.salesman_id = s.salesman_id;
```

**Output:**

<img width="1335" height="694" alt="image" src="https://github.com/user-attachments/assets/075ed3b2-abfd-4e9a-bc82-2205fc821292" />


**Question 7**
---
<img width="1559" height="386" alt="image" src="https://github.com/user-attachments/assets/bf41ac34-da01-42bb-85e4-c26bb87ea62c" />


```sql
SELECT
    p.first_name AS patient_name,
    d.first_name AS doctor_name
FROM patients p
INNER JOIN doctors d
    ON p.doctor_id = d.doctor_id
WHERE p.discharge_date IS NULL;

```

**Output:**

<img width="489" height="305" alt="image" src="https://github.com/user-attachments/assets/192ebdf4-5cce-48f8-9f3b-7e295f468741" />


**Question 8**
---



```sql
SELECT
    c.cust_name AS "Customer Name",
    c.city,
    s.name AS Salesman,
    s.commission
FROM customer c
INNER JOIN salesman s
ON c.salesman_id = s.salesman_id
WHERE s.commission > 0.12;
```

**Output:**
<img width="831" height="466" alt="image" src="https://github.com/user-attachments/assets/7fe420dc-a59c-4972-9580-ec2d5af72fd8" />






**Question 9**
---
<img width="1296" height="276" alt="image" src="https://github.com/user-attachments/assets/82a29a09-099f-4de9-bbf6-84f42a187c43" />



```sql
SELECT
    s.name,
    c.cust_name,
    c.city,
    c.grade,
    c.salesman_id
FROM salesman s
LEFT JOIN customer c
    ON s.salesman_id = c.salesman_id;
```

**Output:**

<img width="1455" height="419" alt="image" src="https://github.com/user-attachments/assets/ed2a24ce-5efb-40d0-acca-f42388689643" />


**Question 10**
<img width="1306" height="404" alt="image" src="https://github.com/user-attachments/assets/c443d3d9-999e-4892-b7ca-ec9e15efbdb2" />




```sql
SELECT
    p.*
FROM patients p
INNER JOIN doctors d
    ON p.doctor_id = d.doctor_id
WHERE d.first_name = 'John'
  AND d.last_name = 'Smith';
```

**Output:**

<img width="1200" height="264" alt="image" src="https://github.com/user-attachments/assets/50bf9f32-9b2b-4c59-85aa-0b9e6647465b" />



## RESULT
Thus, the SQL queries to implement different types of joins have been executed successfully.
