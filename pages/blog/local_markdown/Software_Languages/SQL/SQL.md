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

## SELECT and FROM
Retrieve specific columns from a table.
```SQL
SELECT name, email
FROM Person;
```