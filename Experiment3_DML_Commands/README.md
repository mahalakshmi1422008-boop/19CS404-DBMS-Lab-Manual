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
<img width="914" height="469" alt="image" src="https://github.com/user-attachments/assets/55046b16-cb9d-4276-b64e-48eef0eeb895" />


```sql
select PatientID,count(Medications) AS AvgMedications
From MedicalRecords
Group by PatientID;
```

**Output:**

<img width="629" height="614" alt="image" src="https://github.com/user-attachments/assets/98908e7c-9c83-4de2-8646-ecb785a088db" />


**Question 2**
---
<img width="944" height="584" alt="image" src="https://github.com/user-attachments/assets/b999ae99-a100-49f6-80ac-7dd678b8b09f" />

```sql
select Medication, AVG(Dosage) AS AvgDosage
from Prescriptions
Group by Medication;
```

**Output:**

<img width="595" height="759" alt="image" src="https://github.com/user-attachments/assets/54f5089c-cf8d-484f-b3a2-41d0ce8713f7" />

**Question 3**
---
<img width="929" height="389" alt="image" src="https://github.com/user-attachments/assets/ffb627b7-1311-4a7d-823e-97748655731e" />


```sql
select Diagnosis, count(*) as DiagnosisCount
From MedicalRecords
Group by Diagnosis
Order by DiagnosisCount Desc
LIMIT 1;
```

**Output:**

<img width="1145" height="396" alt="image" src="https://github.com/user-attachments/assets/6fa88200-2fc9-4c7d-9d84-499d7e4884f0" />


**Question 4**
---
<img width="724" height="445" alt="image" src="https://github.com/user-attachments/assets/53eef5e8-aafd-458a-a14a-db19ac96ce5e" />


```sql
select AVG(LENGTH(name)) as avg_name_length
From customer
where city = 'Chennai';
```

**Output:**

<img width="486" height="339" alt="image" src="https://github.com/user-attachments/assets/e4423053-4945-4d7c-9f57-396130f3282f" />


**Question 5**
---
<img width="929" height="481" alt="image" src="https://github.com/user-attachments/assets/b9186f9b-e356-463a-baf3-025aaa24fe2b" />


```sql
select COUNT(*) as COUNT
from customer
where grade IS NOT NULL;
```

**Output:**

<img width="420" height="346" alt="image" src="https://github.com/user-attachments/assets/641c61db-f232-41ca-b658-79243232033c" />


**Question 6**
---
<img width="686" height="441" alt="image" src="https://github.com/user-attachments/assets/11cb4eab-fffc-405b-ad64-8c2bf998f8ad" />


```sql
select name,email,LENGTH(email) AS min_email_length
from customer
order by LENGTH(email) ASC
LIMIT 1;
```

**Output:**

<img width="981" height="371" alt="image" src="https://github.com/user-attachments/assets/b13946bd-48ef-41e4-b8a7-a8f8e5c1434f" />

**Question 7**
---
<img width="611" height="432" alt="image" src="https://github.com/user-attachments/assets/bcb7ecd8-5070-4963-ba87-612cdeffe5bc" />


```sql
select COUNT(*) as employees_in_california
From employee
where city = 'California';
```

**Output:**

<img width="571" height="371" alt="image" src="https://github.com/user-attachments/assets/5c765659-c50b-48b1-af2e-87baad49655d" />


**Question 8**
---
<img width="1219" height="496" alt="image" src="https://github.com/user-attachments/assets/772319c1-563c-4dc1-a59c-1d3f8c3566de" />


```sql
select age, AVG(income)
From employee
Group By age
HAving AVG(income) between 300000 AND 500000;
```

**Output:**

<img width="546" height="377" alt="image" src="https://github.com/user-attachments/assets/8758373a-c449-4966-abf4-d56f60ff09b5" />


**Question 9**
---
<img width="836" height="531" alt="image" src="https://github.com/user-attachments/assets/3d5ccdfb-eaef-4bf0-909b-8a5b568131ea" />


```sql
select address , AVG(salary)
from customer1
group by address
having AVG(salary) <15000
```

**Output:**

<img width="646" height="649" alt="image" src="https://github.com/user-attachments/assets/53f01942-c6e3-476f-afc1-5bb801b7492f" />


**Question 10**
---
<img width="1254" height="466" alt="image" src="https://github.com/user-attachments/assets/6a964e9c-e897-422a-826f-389321e91e6e" />


```sql
select age ,MIN(income)
from employee
group by age
having MIN(income) <400000;
```

**Output:**

<img width="616" height="429" alt="image" src="https://github.com/user-attachments/assets/4e2ab8ac-4538-4d1c-96b4-4eefcf362953" />


## RESULT
Thus, the SQL queries to implement DML commands have been executed successfully.
