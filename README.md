# MySQL Practice – Full Stack Web Development in Java

## About the Project

This repository contains SQL practical exercises completed as part of the **9-Day Full Stack Web Development in Java Training**.

The exercises focus on understanding MySQL fundamentals through hands-on implementation, including creating tables, inserting records, modifying table structures, retrieving data, applying conditions, performing joins, and using aggregate functions.

## Objectives

- Understand database and table creation using `CREATE`.
- Modify existing tables using `ALTER TABLE`.
- Add and rename columns.
- Insert records using `INSERT INTO`.
- Retrieve records using `SELECT` and `FROM`.
- Filter records using `WHERE`.
- Sort records using `ORDER BY ASC`.
- Combine related tables using `LEFT JOIN` and `RIGHT JOIN`.
- Perform calculations using aggregate functions.
- Apply comparison operators such as `=`, `>`, and `<`.

## Technologies Used

- **Database:** MySQL
- **Language:** SQL
- **Training:** Full Stack Web Development in Java

---

## Task 1: Library Management System

### Description

Created two connected tables, `books` and `members`, to represent a basic library management system.

The `members` table references the `books` table through a foreign key (`borrowedBook_id`).

### 1. Create Books Table

```sql
CREATE TABLE books (
    book_id INT PRIMARY KEY,
    bookName VARCHAR(200),
    genre VARCHAR(100),
    price DECIMAL(6,2)
);
```

### 2. Insert Book Records

```sql
INSERT INTO books (book_id, bookName, genre, price) VALUES
(101, 'Database Systems', 'Computer Science', 550.00),
(102, 'Artificial Intelligence', 'Computer Science', 620.00),
(103, 'Engineering Math', 'Mathematics', 450.00),
(104, 'Discrete Structures', 'Mathematics', 480.00);

SELECT * FROM books;
```

### 3. Create Members Table with Foreign Key

```sql
CREATE TABLE members (
    mem_id INT PRIMARY KEY,
    memName VARCHAR(200),
    borrowedBook_id INT,
    FOREIGN KEY (borrowedBook_id) REFERENCES books(book_id)
);
```

### 4. Insert Member Records

```sql
INSERT INTO members (mem_id, memName, borrowedBook_id) VALUES
(1, 'Aarav', 101),
(2, 'Sneha', 102),
(3, 'Rohan', 101),
(4, 'Priya', NULL);

SELECT * FROM members;
```

### 5. Alter Table – Add Column

Added an `author` column to the existing books table.

```sql
ALTER TABLE books ADD COLUMN author VARCHAR(100);
```

Updated the author details:

```sql
UPDATE books SET author = 'Samantha V.' WHERE book_id = 101;
UPDATE books SET author = 'George Freinkinstein' WHERE book_id = 102;
UPDATE books SET author = 'Hitashi Murakami' WHERE book_id = 103;
UPDATE books SET author = 'Sanyog Joshi' WHERE book_id = 104;
```

### 6. Alter Table – Rename Column

Renamed the `author` column to `writers`.

```sql
ALTER TABLE books RENAME COLUMN author TO writers;

SELECT * FROM books;
```

### 7. WHERE and ORDER BY (ASC)

Retrieved books belonging to the Computer Science genre and sorted them by price in ascending order.

```sql
SELECT bookName, price
FROM books
WHERE genre = 'Computer Science'
ORDER BY price ASC;
```

### 8. RIGHT JOIN

Retrieved all books along with their borrowing members, including books that have not been borrowed.

```sql
SELECT members.memName, books.bookName
FROM members
RIGHT JOIN books
ON members.borrowedBook_id = books.book_id;
```

### 9. LEFT JOIN

Retrieved all members along with their borrowed books, including members who have not borrowed any book.

```sql
SELECT members.memName, books.bookName
FROM members
LEFT JOIN books
ON members.borrowedBook_id = books.book_id;
```

---

## Task 2: Aggregate Functions Using Orders Table

### Description

Created a separate `orders` table containing product details, categories, quantities, and prices.

This exercise demonstrates the use of SQL aggregate functions to perform calculations on table records.

### 1. Create Orders Table

```sql
CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    product_name VARCHAR(100),
    category VARCHAR(50),
    quantity INT,
    price DECIMAL(8, 2)
);
```

### 2. Insert Order Records

```sql
INSERT INTO orders (order_id, product_name, category, quantity, price) VALUES
(1, 'Wireless Mouse', 'Accessories', 4, 800.00),
(2, 'Mechanical Keyboard', 'Accessories', 2, 2500.00),
(3, 'Gaming Monitor', 'Displays', 1, 15000.00),
(4, 'USB-C Hub', 'Accessories', 5, 1200.00),
(5, 'Office Laptop', 'Computers', 1, 55000.00),
(6, '4K Monitor', 'Displays', 2, 28000.00);
```

### 3. COUNT() Function

Counted the total number of orders belonging to the Accessories category.

```sql
SELECT COUNT(*) AS total_accessory_orders
FROM orders
WHERE category = 'Accessories';
```

**Expected Result:** 3

### 4. SUM() Function

Calculated the total quantity of products whose price is greater than 2000.

```sql
SELECT SUM(quantity) AS expensive_items_sold
FROM orders
WHERE price > 2000;
```

**Expected Result:** 6

### 5. AVG() Function

Calculated the average price of products costing less than 10000.

```sql
SELECT AVG(price) AS avg_budget_price
FROM orders
WHERE price < 10000;
```

**Expected Result:** 1500.00

---

## SQL Concepts Covered

| SQL Command / Function | Purpose |
|---|---|
| `CREATE` | Creates database tables |
| `ALTER TABLE ADD COLUMN` | Adds a new column |
| `ALTER TABLE RENAME COLUMN` | Renames an existing column |
| `INSERT INTO` | Inserts records |
| `SELECT` | Retrieves data |
| `FROM` | Specifies the source table |
| `WHERE` | Filters records |
| `ORDER BY ASC` | Sorts records in ascending order |
| `LEFT JOIN` | Returns all records from the left table and matching records from the right |
| `RIGHT JOIN` | Returns all records from the right table and matching records from the left |
| `COUNT()` | Counts records |
| `SUM()` | Calculates the total |
| `AVG()` | Calculates the average |

### Comparison Operators

| Operator | Meaning | Example |
|---|---|---|
| `=` | Equal to | `WHERE category = 'Accessories'` |
| `>` | Greater than | `WHERE price > 2000` |
| `<` | Less than | `WHERE price < 10000` |

## Learning Outcome

Through these exercises, I gained practical experience in writing SQL queries, managing relational tables, establishing relationships using foreign keys, retrieving related records using joins, and performing calculations using aggregate functions.

This practical session helped strengthen my understanding of database management as an important part of full-stack development.

---

**Part of:** 9-Day Full Stack Web Development in Java Training

**Topic:** MySQL – SQL Commands, Joins and Aggregate Functions
