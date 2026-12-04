# Experiment 3: DML Commands

## AIM
To study and implement DML (Data Manipulation Language) commands.

## THEORY

### 1. INSERT INTO
Used to add records into a relation.
These are three type of INSERT INTO queries which are as
A)Inserting a single record
**Syntax (Single Row):**
```sql
INSERT INTO table_name (field_1, field_2, ...) VALUES (value_1, value_2, ...);
```
**Syntax (Multiple Rows):**
```sql
INSERT INTO table_name (field_1, field_2, ...) VALUES
(value_1, value_2, ...),
(value_3, value_4, ...);
```
**Syntax (Insert from another table):**
```sql
INSERT INTO table_name SELECT * FROM other_table WHERE condition;
```
### 2. UPDATE
Used to modify records in a relation.
Syntax:
```sql
UPDATE table_name SET column1 = value1, column2 = value2 WHERE condition;
```
### 3. DELETE
Used to delete records from a relation.
**Syntax (All rows):**
```sql
DELETE FROM table_name;
```
**Syntax (Specific condition):**
```sql
DELETE FROM table_name WHERE condition;
```
### 4. SELECT
Used to retrieve records from a table.
**Syntax:**
```sql
SELECT column1, column2 FROM table_name WHERE condition;
```
**Question 1**
Write a SQL statement to Increase the salary by 500 and email as 'updated' for employees with job ID 'SA_REP' and commission percentage greater than 0.15

Employees table

---------------
employee_id
first_name
last_name
email
phone_number
hire_date
job_id
salary
commission_pct
manager_id
department_id
For example:

Test	Result
SELECT EMPLOYEE_ID, FIRST_NAME, EMAIL, SALARY, JOB_ID FROM EMPLOYEES 
WHERE job_id = 'SA_REP' AND EMAIL='updated' LIMIT 5;
EMPLOYEE_ID  FIRST_NAME  EMAIL       SALARY      JOB_ID
-----------  ----------  ----------  ----------  ----------
150          Peter       updated     10500       SA_REP
151          David       updated     10000       SA_REP
152          Peter       updated     9500        SA_REP
153          Christophe  updated     8500        SA_REP
154          Nanette     updated     8000        SA_REP
Answer:(penalty regime: 0 %)

```sql
update employees
set salary = salary + 500,
email='updated'
where job_id='SA_REP'
AND commission_pct>0.15;
```

**Output:**


<img width="1121" height="374" alt="image" src="https://github.com/user-attachments/assets/5f4580bb-33f1-4213-876d-e0ea1e25cc89" />



**Question 2**
---
Write a SQL statement to change the email column of employees table with 'Unavailable' for all employees in employees table.

Employees table

---------------
employee_id
first_name
last_name
email
phone_number
hire_date
job_id
salary
commission_pct
manager_id
department_id
 

For example:

Test	Result
SELECT EMPLOYEE_ID,FIRST_NAME,EMAIL FROM EMPLOYEES LIMIT 2;
EMPLOYEE_ID  FIRST_NAME  EMAIL
-----------  ----------  -----------
100          Steven      Unavailable
101          Neena       Unavailable
Answer:(penalty regime: 0 %)

```sql
update employees
set email='Unavailable'
```

**Output:**


<img width="835" height="327" alt="image" src="https://github.com/user-attachments/assets/d6c0d4ff-4539-48fc-aca9-e8201fa9dea0" />


**Question 3**
---

<img width="775" height="281" alt="image" src="https://github.com/user-attachments/assets/3ff70959-35ea-4d2a-8d1c-ec43499fb24c" />



```sql
update products 
set reorder_lvl=20
where quantity <10 and category ='Snacks';
```

**Output:**


<img width="1457" height="379" alt="image" src="https://github.com/user-attachments/assets/3a70d339-abca-4113-b9f4-9a56e99a2db5" />



**Question 4**
---
Write a SQL statement to Update the grade of all customers in Chennai city as  5. 

Customer table (customer_id,cust_name,city,grade,salesman_id)

Answer:(penalty regime: 0 %)




```sql
update Customer 
set grade=5
where city='Chennai';
```

**Output:**



<img width="1196" height="370" alt="image" src="https://github.com/user-attachments/assets/2cf9bc7b-80f9-4e2a-86fb-a7601f0d4ff4" />



**Question 5**
---
Decrease the reorder level by 30 percent where the product name contains 'cream' and quantity in stock is higher than reorder level in the products table.

PRODUCTS TABLE

name               type
-----------------  ---------------
product_id         INT
product_name       VARCHAR(100)
category           VARCHAR(50)
cost_price         DECIMAL(10,2)
sell_price         DECIMAL(10,2)
reorder_lvl        INT
quantity           INT
supplier_id        INT
 

For example:

Test	Result
select changes();
changes()
----------
3



```sql
update products
set reorder_lvl = reorder_lvl*0.7
where product_name LIKE '%cream%'
and quantity >reorder_lvl;
```

**Output:**

<img width="1846" height="256" alt="image" src="https://github.com/user-attachments/assets/0bebbd6a-7f94-40d8-a41d-83cf7a2363dd" />



**Question 6**
---
Write a SQL query to Delete customers from 'customer' table where 'GRADE' is odd.

Sample table: Customer

+-----------+-------------+-------------+--------------+--------------+-------+-------------+-------------+-------------+---------------+--------------+------------+  
|CUST_CODE  | CUST_NAME   | CUST_CITY   | WORKING_AREA | CUST_COUNTRY | GRADE | OPENING_AMT | RECEIVE_AMT | PAYMENT_AMT |OUTSTANDING_AMT| PHONE_NO     | AGENT_CODE |
+-----------+-------------+-------------+--------------+--------------+-------+-------------+-------------+-------------+---------------+--------------+------------+
| C00013    | Holmes      | London      | London       | UK           |     2 |     6000.00 |     5000.00 |     7000.00 |       4000.00 | BBBBBBB      | A003       |
| C00001    | Micheal     | New York    | New York     | USA          |     2 |     3000.00 |     5000.00 |     2000.00 |       6000.00 | CCCCCCC      | A008       |
| C00020    | Albert      | New York    | New York     | USA          |     3 |     5000.00 |     7000.00 |     6000.00 |       6000.00 | BBBBSBB      | A008       |
For example:

Test	Result
select changes();
changes()
----------
14
Answer:(penalty regime: 0 %)


```sql
delete from customer
where GRADE%2=1;
```

**Output:**


<img width="1866" height="315" alt="image" src="https://github.com/user-attachments/assets/2050b65b-b141-4787-a977-90c4f0d5752d" />


**Question 7**
---
Write a SQL query to Delete customers from 'customer' table where 'CUST_COUNTRY' is neither 'India' nor 'USA'.

Sample table: Customer

+-----------+-------------+-------------+--------------+--------------+-------+-------------+-------------+-------------+---------------+--------------+------------+  
|CUST_CODE  | CUST_NAME   | CUST_CITY   | WORKING_AREA | CUST_COUNTRY | GRADE | OPENING_AMT | RECEIVE_AMT | PAYMENT_AMT |OUTSTANDING_AMT| PHONE_NO     | AGENT_CODE |
+-----------+-------------+-------------+--------------+--------------+-------+-------------+-------------+-------------+---------------+--------------+------------+
| C00013    | Holmes      | London      | London       | UK           |     2 |     6000.00 |     5000.00 |     7000.00 |       4000.00 | BBBBBBB      | A003       |
| C00001    | Micheal     | New York    | New York     | USA          |     2 |     3000.00 |     5000.00 |     2000.00 |       6000.00 | CCCCCCC      | A008       |
| C00020    | Albert      | New York    | New York     | USA          |     3 |     5000.00 |     7000.00 |     6000.00 |       6000.00 | BBBBSBB      | A008       |
For example:

Test	Result
select changes();
changes()
----------
11
Answer:(penalty regime: 0 %)


```sql
delete from customer
where CUST_COUNTRY<> 'India' AND CUST_COUNTRY<>'USA';
```

**Output:**


<img width="1831" height="366" alt="image" src="https://github.com/user-attachments/assets/3f271712-65b9-40c6-9f2d-ccce787da0b3" />





**Question 8**
---
Write a SQL query to Delete a Specific Surgery whose ID is 3

Sample table: Surgeries

attributes: surgery_id, patient_id, surgeon_id, surgery_date
For example:

Test	Result
SELECT * FROM surgeries;
surgery_id  patient_id  surgeon_id  surgery_date
----------  ----------  ----------  ------------
1           1           1           2024-01-15
2           2           2           2024-02-28
3           3           3           2024-03-25
surgery_id  patient_id  surgeon_id  surgery_date
----------  ----------  ----------  ------------
1           1           1           2024-01-15
2           2           2           2024-02-28
Answer:(penalty regime: 0 %)



```sql
delete from surgeries
where surgery_id=3;
```

**Output:**


<img width="1182" height="425" alt="image" src="https://github.com/user-attachments/assets/ff601df6-c0c5-43b9-8b9b-a77f21fef790" />



**Question 9**
---
Write a SQL query to Delete a Specific Surgery which was made on 28th Feb 2024.

Sample table: Surgeries

attributes: surgery_id, patient_id, surgeon_id, surgery_date
For example:

Test	Result
SELECT * FROM surgeries;
surgery_id  patient_id  surgeon_id  surgery_date
----------  ----------  ----------  ------------
1           1           1           2024-01-15
2           2           2           2024-02-28
3           3           3           2024-03-25
surgery_id  patient_id  surgeon_id  surgery_date
----------  ----------  ----------  ------------
1           1           1           2024-01-15
3           3           3           2024-03-25
Answer:(penalty regime: 0 %)


```sql
delete from surgeries
where surgery_date='2024-02-28';
```

**Output:**


<img width="1281" height="446" alt="image" src="https://github.com/user-attachments/assets/cc67af5b-e5ac-41cb-a94f-572f2af4670b" />



**Question 10**
---
Write a SQL query to Delete All Doctors with a NULL Last Name

Sample table: Doctors

attributes : doctor_id, first_name, last_name, specialization
For example:

Test	Result
SELECT * FROM doctors;
doctor_id   first_name  last_name   specialization
----------  ----------  ----------  --------------
1           John        Smith       Cardiology
2           Emily       Johnson     Orthopedics
3           Michael     Brown       Pediatrics
4           Febin                   Cardiology
doctor_id   first_name  last_name   specialization
----------  ----------  ----------  --------------
1           John        Smith       Cardiology
2           Emily       Johnson     Orthopedics
3           Michael     Brown       Pediatrics
Answer:(penalty regime: 0 %)


```sql
delete from Doctors
where last_name IS NULL;
```

**Output:**


<img width="1175" height="679" alt="image" src="https://github.com/user-attachments/assets/959ed598-5d42-4799-bbd6-a1c677486438" />



## RESULT
Thus, the SQL queries to implement DML commands have been executed successfully.
