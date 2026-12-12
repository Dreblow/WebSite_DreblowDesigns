---
title: SQL Cheat Sheet
description: Tips and tricks for SQL
keywords: SQL, Guide, How-to
author: Derek Dreblow
version: 2026-12-11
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
#### Without DISTINCT
```bash
alice@example.com
bob@example.com
alice@example.com
david@example.com
bob@example.com

> 5 records
```

#### With DISTINCT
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

### SELF JOIN
Join a table against itself to compare its own records.

```SQL
SELECT A.email
FROM Person AS A
JOIN Person AS B
ON A.email = B.email
WHERE A.id != B.id;
```

This is exactly the technique used in LeetCode 182.

I think this is a good spot to end on, lets just call this WIP 😉