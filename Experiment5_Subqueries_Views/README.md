# Experiment 5: Subqueries and Views

## AIM
To study and implement subqueries and views.

## THEORY

### Subqueries
A subquery is a query inside another SQL query and is embedded in:
- WHERE clause
- HAVING clause
- FROM clause

**Types:**
- **Single-row subquery**:
  Sub queries can also return more than one value. Such results should be made use along with the operators in and any.
- **Multiple-row subquery**:
  Here more than one subquery is used. These multiple sub queries are combined by means of ‘and’ & ‘or’ keywords.
- **Correlated subquery**:
  A subquery is evaluated once for the entire parent statement whereas a correlated Sub query is evaluated once per row processed by the parent statement.

**Example:**
```sql
SELECT * FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);
```
### Views
A view is a virtual table based on the result of an SQL SELECT query.
**Create View:**
```sql
CREATE VIEW view_name AS
SELECT column1, column2 FROM table_name WHERE condition;
```
**Drop View:**
```sql
DROP VIEW view_name;
```

**Question 1**
--
<img width="1136" height="505" alt="image" src="https://github.com/user-attachments/assets/c9926f0b-d0d7-4287-830b-f3c81aeb4580" />


```sql
SELECT 
    department_id, 
    department_name
FROM 
    Departments
WHERE 
    LENGTH(department_name) > (
        SELECT AVG(LENGTH(department_name)) 
        FROM Departments
    );
```

**Output:**

<img width="634" height="481" alt="image" src="https://github.com/user-attachments/assets/4e5ec601-b08d-4ea7-a42b-7369f305d515" />


**Question 2**
---
<img width="1187" height="674" alt="image" src="https://github.com/user-attachments/assets/62752175-bbf7-461c-a3ab-f4e0d0abdbe8" />


```sql
SELECT id, name, age, city, income
FROM Employee
WHERE age < (
    SELECT AVG(age)
    FROM Employee
    WHERE income > 1000000
);

```

**Output:**

<img width="1332" height="405" alt="image" src="https://github.com/user-attachments/assets/f87ad885-9a8f-479a-94e1-c157657bb2f4" />


**Question 3**
---
<img width="1080" height="424" alt="image" src="https://github.com/user-attachments/assets/e5163926-1de6-4f39-a704-840e7d1efc37" />


```sql
SELECT 
    grade, 
    COUNT(*)
FROM 
    customer
GROUP BY 
    grade
HAVING 
    grade > (
        SELECT AVG(grade) 
        FROM customer 
        WHERE city = 'New York'
    );

```

**Output:**

<img width="516" height="347" alt="image" src="https://github.com/user-attachments/assets/78453254-8acc-4fb6-a167-30873084678d" />


**Question 4**
---
<img width="881" height="647" alt="image" src="https://github.com/user-attachments/assets/6a7321c3-a58e-483f-bd95-2d02e60b0b55" />


```sql
SELECT * FROM CUSTOMERS WHERE AGE < 30;

```

**Output:**

<img width="1051" height="541" alt="image" src="https://github.com/user-attachments/assets/3f2c634a-7de4-4f2d-8cc3-6102a2dd1f35" />


**Question 5**
---
<img width="832" height="544" alt="image" src="https://github.com/user-attachments/assets/b33d55cd-c9f9-4674-b9bf-de33f9ef7aa3" />


```sql
SELECT *
FROM CUSTOMERS
WHERE SALARY = 1500;

```

**Output:**

<img width="1105" height="352" alt="image" src="https://github.com/user-attachments/assets/b376a1b5-66b8-4fe8-9269-cc8bc2bbb608" />


**Question 6**
---
<img width="776" height="546" alt="image" src="https://github.com/user-attachments/assets/b83691a6-6694-4127-bade-17521e87ca17" />


```sql
SELECT * 
FROM CUSTOMERS 
WHERE SALARY < 2500;

```

**Output:**

<img width="1054" height="436" alt="image" src="https://github.com/user-attachments/assets/6bd9e385-2edd-427f-8b70-3be3b453ddd6" />


**Question 7**
---
<img width="1252" height="636" alt="image" src="https://github.com/user-attachments/assets/974f4d0b-80fb-404f-a861-a294a013b6db" />


```sql
SELECT 
    o.ord_no, 
    o.purch_amt, 
    o.ord_date, 
    o.customer_id, 
    o.salesman_id
FROM orders o
JOIN salesman s 
    ON o.salesman_id = s.salesman_id
WHERE s.name = 'Paul Adam';

```

**Output:**

<img width="1026" height="372" alt="image" src="https://github.com/user-attachments/assets/fa58e2a3-26d1-462a-8d9d-1b7a1bb64c7f" />


**Question 8**
---
<img width="886" height="487" alt="image" src="https://github.com/user-attachments/assets/0444f4a4-9c71-4f0c-848d-09e193905b01" />


```sql
SELECT name, city
FROM customer
WHERE city IN (
    SELECT city
    FROM customer
    WHERE id IN (3, 7)
);

```

**Output:**

<img width="536" height="432" alt="image" src="https://github.com/user-attachments/assets/7c4fd14d-b583-4a9e-bdcc-0243b4c2fd35" />



**Question 9**
---
<img width="1155" height="690" alt="image" src="https://github.com/user-attachments/assets/ddb75b02-a9d9-491e-a897-042099aefe1d" />

```sql
SELECT
    o.ord_no,
    o.purch_amt,
    o.ord_date,
    o.customer_id,
    o.salesman_id
FROM orders o
JOIN salesman s
ON o.salesman_id = s.salesman_id
WHERE s.city = 'New York';
```

**Output:**

<img width="1021" height="441" alt="image" src="https://github.com/user-attachments/assets/7c6196cc-bbae-4cd0-ac36-e0a6fd971cb6" />


**Question 10**
---
<img width="936" height="499" alt="image" src="https://github.com/user-attachments/assets/a9749214-aa87-423a-b9b0-ebfccae287de" />


```sql
SELECT name
FROM customer
WHERE phone IN (
    SELECT phone
    FROM customer
    WHERE phone IS NOT NULL
    GROUP BY phone
    HAVING COUNT(*) = 1
);

```

**Output:**

<img width="527" height="442" alt="image" src="https://github.com/user-attachments/assets/c64ca623-0648-4cad-b2ee-fea64cecfc82" />



## RESULT
Thus, the SQL queries to implement subqueries and views have been executed successfully.
