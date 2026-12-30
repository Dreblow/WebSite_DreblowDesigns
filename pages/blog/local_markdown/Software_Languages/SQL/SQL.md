---
title: SQL Cheat Sheet
description: Tips and tricks for SQL
keywords: SQL, Guide, How-to
author: Derek Dreblow
version: 2026-12-28
categories:
  - SQL
tags:
  - SQL
  - SQLite
  - Guide
---

<!-- render: git-wiki-style-blog -->
# SQL Developer Toolbox
I have been hammering away on Leetcode and ran into SQL! I typically writt in VB, C# and Swift, so SQL is brand new. I said why not, I think SQL is worth while. It does come up and having a fundamental understanding of SQL is really worth anyone's while. 

<!-- render: command-card-two-row -->

## Fundamental SQL commands
```bash
# Select columns to return.
SELECT	

# Specify the source table.
FROM	

# Assign an alias to a table or column.
AS	

# Remove duplicate results.
DISTINCT	

# Filter individual rows.
WHERE	

# Combine rows from tables.
JOIN	

# Define the relationship between joined tables.
ON	

# Group rows by common values.
GROUP BY	

# Filter grouped results.
HAVING	

# Sort the results.
ORDER BY	

# Restrict the number of returned rows.
LIMIT	

# Insert new records.
INSERT INTO	

# Modify existing records.
UPDATE	

# Remove existing records.
DELETE	
```

<!-- render: git-wiki-style-blog -->
## Example database
Let's use the same table throughout the documentation so that every example builds upon the previous one.

#### Person
| id |	name | email |
| :--- | :---: | :--- |
|1|	Alice |	alice@example.com |
|2|	Bob	| bob@example.com |
|3|	Charlie	| alice@example.com |
|4|	David	| david@example.com |
|5|	Emily	| bob@example.com |

### SELECT and FROM
* Retrieve specific columns from a table.
```SQL
SELECT name, email
FROM Person;
```

* Retrieve all columns from a table.
```SQL
SELECT *
FROM Person;
```

### AS — Aliases
Assign a temporary name to a table or column. This does not modify the database.

#### Table alias
```SQL
SELECT P.email
FROM Person AS P;
```

#### Column alias
```SQL
SELECT email AS EmailAddress
FROM Person;
```
>Aliases are particularly useful when working with multiple tables containing the same column names.


#### WHERE — Filtering
Filter rows based on a condition.

```SQL
SELECT *
FROM Person
WHERE id > 2;
```

##### Comparison operators

|Operator | Description |
| :--- | :--- |
|= | Equal to |
|!=	| Not equal to |
|<>	| Not equal to |
|>	| Greater than |
|<	| Less than |
|>=	| Greater than or equal to |
|<= | Less than or equal to |
|BETWEEN | Within an inclusive range |
|IN	| Matches a value in a collection |
|LIKE | Matches a pattern |
|IS NULL |	Value is null |
|IS NOT NULL | Value is not null |

##### Logical operators

```SQL
SELECT *
FROM Person
WHERE id > 1 AND id < 5;
```

```SQL
SELECT *
FROM Person
WHERE id = 1 OR id = 5;
```

```SQL
SELECT *
FROM Person
WHERE NOT id = 1;
```

### DISTINCT — Removing duplicates
Return only unique values or combinations of selected values.

```SQL
SELECT DISTINCT email
FROM Person;
```

<!-- render: command-card-one-row -->
## Without DISTINCT
```bash
alice@example.com
bob@example.com
alice@example.com
david@example.com
bob@example.com

> 5 records
```

## With DISTINCT
```bash
alice@example.com
bob@example.com
david@example.com

> 3 records
```

<!-- render: git-wiki-style-blog -->

### JOIN — Combining tables
A `JOIN` combines rows based on a relationship between tables. The `ON` clause defines that relationship.

![SQL JOIN combine tables](support/combining_tables.webp)

| Join type |	Description |
| :--- | :--- |
| INNER JOIN |	Return matching records from both tables. |
| LEFT JOIN	| Return all left-table records and matching right-table records. |
| RIGHT JOIN |	Return all right-table records and matching left-table records. |
| FULL OUTER JOIN	| Return matching and unmatched records from both tables. |
| CROSS JOIN |	Return every possible combination of rows. |
| SELF JOIN	| Join a table to itself using aliases. |

**MySQL notes:** `JOIN` defaults to `INNER JOIN`. MySQL does not directly support `FULL OUTER JOIN`. A self join is a technique rather than a separate SQL keyword

---
---

## LeetCode Applications

This section contains practical examples of SQL
questions encountered throughout my LeetCode
journey.

Each example demonstrates how mathematical properties can
be applied to solve programming problems efficiently.

---

### 175. Combine Two Tables

[LeetCode – Combine Two Tables](https://leetcode.com/problems/combine-two-tables/)

**Intuition**

Combine information from two tables using their shared `personId`. Since every person must appear in the result regardless of whether they have an address, use a `LEFT JOIN`.

**Approach**

1. Select the required columns: `firstName`, `lastName`, `city`, and `state`.
2. Use `Person` as the primary table.
3. Use `LEFT JOIN` to combine the `Person` and `Address` tables.
4. Use `ON` to establish the relationship between the tables through `personId`.
5. If a matching address does not exist, the address columns will contain `NULL`.

```sql
SELECT firstName, lastName, city, state
FROM Person
LEFT JOIN Address
ON Person.personId = Address.personId;
```

**Complexity**

- Time: O(n × m) — worst-case comparison using a naive nested-loop join, where n and m represent the number of records in each table.
- Space: Depends on the join algorithm selected by the database engine.

Actual performance depends on indexing and query optimization.

**Takeaway**

A `LEFT JOIN` preserves every record from the left table, even when no matching record exists in the right table. Unmatched columns from the right table are returned as `NULL`.

---

### 181. Employees Earning More Than Their Managers

[LeetCode – Employees Earning More Than Their Managers](https://leetcode.com/problems/employees-earning-more-than-their-managers/)

**Intuition**

Since employees and managers are stored in the same table, use a self join to establish a relationship between each employee and their manager. Once this relationship is established, compare their salaries.

**Approach**

1. Assign the alias `e` to the Employee table to represent employees.
2. Join the Employee table against itself using the alias `m` to represent managers.
3. Use `ON` to match each employee's `managerId` with their manager's `id`.
4. Use `WHERE` to filter employees whose salary exceeds their manager's salary.
5. Return the employee's name using `AS Employee` to satisfy the required output column name.

```sql
SELECT e.name AS Employee
FROM Employee AS e
JOIN Employee AS m
ON e.managerId = m.id
WHERE e.salary > m.salary;
```

**Complexity**

- Time: O(n²) — worst-case complexity using a naive nested-loop join, where n represents the number of employees.
- Space: Depends on the join algorithm selected by the database engine.

Actual performance depends on indexing and query optimization. An index on `id` can significantly improve manager lookups.

**Takeaway**

A self join allows records within the same table to be compared against one another. Table aliases distinguish the roles of each record, making self joins particularly useful for hierarchical relationships such as employees and managers.

---

### 182. Duplicate Emails

[LeetCode – Duplicate Emails](https://leetcode.com/problems/duplicate-emails/)

**Intuition**

Use a self join to compare records within the same table and identify records that share the same email address but have different IDs.

Since multiple records can share the same email address, use `DISTINCT` to ensure each duplicate email is returned only once.

**Approach**

1. Assign the alias `A` to the Person table.
2. Join the Person table against itself using the alias `B`.
3. Use `ON` to match records containing identical email addresses.
4. Use `WHERE` to exclude records that match themselves by requiring different IDs.
5. Use `SELECT DISTINCT` to return each duplicate email address only once.

```sql
SELECT DISTINCT A.email
FROM Person AS A
JOIN Person AS B
ON A.email = B.email
WHERE A.id != B.id;
```

**Complexity**

- Time: O(n²) — worst-case complexity for the self join, where n represents the number of records, excluding any additional sorting required for duplicate elimination.
- Space: Depends on the join algorithm and duplicate elimination strategy selected by the database engine.

Actual performance depends on indexing and query optimization.

**Takeaway**

A self join allows records within the same table to be compared against one another. Combining a self join with `WHERE` excludes self-matching records, while `DISTINCT` eliminates duplicate values from the final result.

---

### 183. Customers Who Never Order

[LeetCode – Customers Who Never Order](https://leetcode.com/problems/customers-who-never-order/)

**Intuition**

Use a `LEFT JOIN` to associate customers with their orders while preserving customers who have never placed an order. Customers without a matching order will have `NULL` values in the columns belonging to the Orders table.

**Approach**

1. Assign the alias `c` to the Customers table.
2. Assign the alias `o` to the Orders table.
3. Use `LEFT JOIN` to preserve every customer regardless of their order history.
4. Use `ON` to match each customer's `id` with the order's `customerId`.
5. Use `WHERE o.id IS NULL` to identify customers without a matching order.
6. Return the customer's name using `AS Customers`.

```sql
SELECT c.name AS Customers
FROM Customers AS c
LEFT JOIN Orders AS o
ON c.id = o.customerId
WHERE o.id IS NULL;
```

**Complexity**

- Time: O(n × m) — worst-case complexity using a naive nested-loop join, where n represents the number of customers and m represents the number of orders.
- Space: Depends on the join algorithm selected by the database engine.

Actual performance depends on indexing and query optimization. An index on `customerId` can improve order lookups.

**Takeaway**

Combining a `LEFT JOIN` with `IS NULL` allows us to identify records that do not have a corresponding match in another table. This technique is known as an anti-join and is particularly useful for identifying missing relationships.

---

### 196. Delete Duplicate Emails

[LeetCode – Delete Duplicate Emails](https://leetcode.com/problems/delete-duplicate-emails/)

**Intuition**

Use a self join to identify records that share the same email address. Since the record with the smallest ID must be preserved, delete any duplicate record that has a larger ID than another record with the same email address.

**Approach**

1. Assign the alias `A` to the Person table.
2. Join the Person table against itself using the alias `B`.
3. Use `ON` to match records containing identical email addresses.
4. Use `WHERE A.id > B.id` to identify duplicate records with larger IDs.
5. Use `DELETE A` to remove the identified records while preserving the record with the smallest ID.

```sql
DELETE A
FROM Person AS A
JOIN Person AS B
ON A.email = B.email
WHERE A.id > B.id;
```

**Complexity**

- Time: O(n²) — worst-case complexity using a naive nested-loop join, where n represents the number of records.
- Space: Depends on the join algorithm and deletion strategy selected by the database engine.

Actual performance depends on indexing, query optimization, and database maintenance operations.

**Takeaway**

A self join can be combined with `DELETE` to remove records based on relationships within the same table. Using a comparison between unique IDs allows us to control which duplicate records are preserved.

In MySQL, specifying `DELETE A` identifies which table alias is targeted for deletion.

---