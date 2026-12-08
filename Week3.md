# WEEK 3 – Relational Database Schema Design

**Project:** Online Library Management System  
**Course Code:** 2526K33B  
**Topic:** Tables, Primary Keys, Foreign Keys, Constraints, and Relationships

---

## Learning Objectives

By the end of this week, you should be able to:

1. Convert an Entity–Relationship (ER) model into relational tables.
2. Identify primary keys and foreign keys.
3. Resolve one-to-one, one-to-many, and many-to-many relationships.
4. Apply constraints to maintain valid and consistent data.
5. Explain the relational schema of the Online Library Management System.

## 1. From ER Model to Relational Schema

A **relational schema** describes the structure of a database using tables, columns, keys, and constraints. It is created from the conceptual ER model by applying mapping rules.

| ER construct | Relational mapping rule |
|---|---|
| Strong entity | Create a table. Use its key attribute as the primary key. |
| Weak entity | Create a table containing the owner's primary key and the weak entity's partial key. The owner's key is also a foreign key. |
| One-to-one (1:1) relationship | Place the primary key of one table as a foreign key in the other table. A `UNIQUE` constraint may be needed to enforce the one-to-one rule. |
| One-to-many (1:N) relationship | Place the primary key from the “one” side as a foreign key in the “many” side table. |
| Many-to-many (M:N) relationship | Create a junction (bridge) table. Its foreign keys normally form a composite primary key. |
| Multivalued attribute | Create a separate table and include a foreign key to the owning table. |

## 2. Online Library Management System – Requirements

The system must manage:

- Library members and their details.
- User login accounts and system roles.
- Books, categories, authors, and publishers.
- Book issue and return transactions.
- Fines for late returns.
- Searching, reporting, and administration.

### Important business rules

1. A book can have multiple authors, and an author can write multiple books. This is a **many-to-many relationship**.
2. Each book belongs to one category. One category can contain many books.
3. Each book has one publisher. One publisher can publish many books.
4. A member can issue books many times over a period of time.
5. An issue transaction can have at most one return record.
6. A fine is recorded only when a book is returned late.
7. A member may optionally be linked to a login account.

## 3. Tables, Keys, and Constraints

The design contains **eleven tables**. The following sections describe their columns, data types, and constraints.

### 3.1 CATEGORY

Stores the categories or genres of books, such as Fiction, Science, and Reference.

| Column | Data type | Constraint |
|---|---|---|
| `category_id` | `NUMBER(6)` | Primary key |
| `category_name` | `VARCHAR2(50)` | Not null, unique |
| `description` | `VARCHAR2(200)` | — |

### 3.2 PUBLISHER

Stores details about the publishing houses that publish books.

| Column | Data type | Constraint |
|---|---|---|
| `publisher_id` | `NUMBER(6)` | Primary key |
| `publisher_name` | `VARCHAR2(100)` | Not null |
| `contact_no` | `VARCHAR2(15)` | — |
| `address` | `VARCHAR2(200)` | — |
| `email` | `VARCHAR2(100)` | Unique |

### 3.3 AUTHOR

Stores author details. A book may have several authors, and an author may write several books.

| Column | Data type | Constraint |
|---|---|---|
| `author_id` | `NUMBER(6)` | Primary key |
| `author_name` | `VARCHAR2(100)` | Not null |
| `biography` | `VARCHAR2(500)` | — |

### 3.4 USER_ROLE

Stores the roles available in the system, such as Admin, Librarian, and Member.

| Column | Data type | Constraint |
|---|---|---|
| `role_id` | `NUMBER(4)` | Primary key |
| `role_name` | `VARCHAR2(30)` | Not null, unique |

### 3.5 BOOK

Stores the main details of each book title. Each book refers to a category and a publisher.

| Column | Data type | Constraint |
|---|---|---|
| `book_id` | `NUMBER(6)` | Primary key |
| `isbn` | `VARCHAR2(20)` | Not null, unique |
| `title` | `VARCHAR2(150)` | Not null |
| `category_id` | `NUMBER(6)` | Foreign key → `CATEGORY(category_id)` |
| `publisher_id` | `NUMBER(6)` | Foreign key → `PUBLISHER(publisher_id)` |
| `price` | `NUMBER(8,2)` | Check: `price >= 0` |
| `total_copies` | `NUMBER(4)` | Check: `total_copies >= 0`; default `1` |
| `available_copies` | `NUMBER(4)` | Check: `available_copies >= 0` |

### 3.6 BOOK_AUTHOR

This is a **junction table** used to resolve the many-to-many relationship between BOOK and AUTHOR. The two columns together form a composite primary key.

| Column | Data type | Constraint |
|---|---|---|
| `book_id` | `NUMBER(6)` | Part of composite primary key; foreign key → `BOOK(book_id)` |
| `author_id` | `NUMBER(6)` | Part of composite primary key; foreign key → `AUTHOR(author_id)` |

**Composite primary key:** (`book_id`, `author_id`)

### 3.7 LIB_USER

Stores login accounts for administrators, librarians, and members.

| Column | Data type | Constraint |
|---|---|---|
| `user_id` | `NUMBER(6)` | Primary key |
| `username` | `VARCHAR2(30)` | Not null, unique |
| `password` | `VARCHAR2(100)` | Not null |
| `role_id` | `NUMBER(4)` | Foreign key → `USER_ROLE(role_id)` |
| `email` | `VARCHAR2(100)` | Unique |
| `created_date` | `DATE` | Default `SYSDATE` |

### 3.8 MEMBER

Stores details of library members, such as students and faculty. A member may optionally be connected to a login account.

| Column | Data type | Constraint |
|---|---|---|
| `member_id` | `NUMBER(6)` | Primary key |
| `member_name` | `VARCHAR2(100)` | Not null |
| `dob` | `DATE` | — |
| `address` | `VARCHAR2(200)` | — |
| `phone` | `VARCHAR2(15)` | — |
| `email` | `VARCHAR2(100)` | Not null, unique |
| `membership_date` | `DATE` | Default `SYSDATE` |
| `membership_type` | `VARCHAR2(20)` | Check: value must be `STUDENT` or `FACULTY` |
| `user_id` | `NUMBER(6)` | Foreign key → `LIB_USER(user_id)`; nullable and unique to enforce the optional 1:1 relationship |

**Design clarification:** The original table description identifies the MEMBER–LIB_USER relationship as optional one-to-one, but the original constraint list does not show `UNIQUE` on `MEMBER.user_id`. Adding `UNIQUE` enforces that a login account can be linked to at most one member. Leaving the column nullable keeps the link optional.

### 3.9 BOOK_ISSUE

Stores each book-issue transaction and identifies the book and member involved.

| Column | Data type | Constraint |
|---|---|---|
| `issue_id` | `NUMBER(8)` | Primary key |
| `book_id` | `NUMBER(6)` | Not null; foreign key → `BOOK(book_id)` |
| `member_id` | `NUMBER(6)` | Not null; foreign key → `MEMBER(member_id)` |
| `issue_date` | `DATE` | Not null; default `SYSDATE` |
| `due_date` | `DATE` | Not null |
| `status` | `VARCHAR2(15)` | Check: `ISSUED` or `RETURNED`; default `ISSUED` |

### 3.10 BOOK_RETURN

Stores the return event for an issued book. The relationship between BOOK_ISSUE and BOOK_RETURN is one-to-one.

| Column | Data type | Constraint |
|---|---|---|
| `return_id` | `NUMBER(8)` | Primary key |
| `issue_id` | `NUMBER(8)` | Not null, unique; foreign key → `BOOK_ISSUE(issue_id)` |
| `return_date` | `DATE` | Not null; default `SYSDATE` |

The `UNIQUE` constraint on `issue_id` ensures that an issue transaction cannot have more than one return record.

### 3.11 FINE

Stores fine details when a book is returned late. A return may have one fine record.

| Column | Data type | Constraint |
|---|---|---|
| `fine_id` | `NUMBER(8)` | Primary key |
| `return_id` | `NUMBER(8)` | Not null, unique; foreign key → `BOOK_RETURN(return_id)` |
| `fine_amount` | `NUMBER(6,2)` | Check: `fine_amount >= 0`; default `0` |
| `payment_status` | `VARCHAR2(10)` | Check: `PAID` or `UNPAID`; default `UNPAID` |
| `payment_date` | `DATE` | — |

The unique foreign key on `return_id` allows at most one fine record for a return. A return does not need to have a fine record.

## 4. Relationship Summary

The following table shows how the eleven tables are connected.

| Parent table | Child table | Cardinality | Foreign key |
|---|---|---|---|
| CATEGORY | BOOK | 1:N | `BOOK.category_id` → `CATEGORY.category_id` |
| PUBLISHER | BOOK | 1:N | `BOOK.publisher_id` → `PUBLISHER.publisher_id` |
| BOOK | BOOK_AUTHOR | 1:N | `BOOK_AUTHOR.book_id` → `BOOK.book_id` |
| AUTHOR | BOOK_AUTHOR | 1:N | `BOOK_AUTHOR.author_id` → `AUTHOR.author_id` |
| USER_ROLE | LIB_USER | 1:N | `LIB_USER.role_id` → `USER_ROLE.role_id` |
| LIB_USER | MEMBER | 1:1 (optional) | `MEMBER.user_id` → `LIB_USER.user_id` |
| MEMBER | BOOK_ISSUE | 1:N | `BOOK_ISSUE.member_id` → `MEMBER.member_id` |
| BOOK | BOOK_ISSUE | 1:N | `BOOK_ISSUE.book_id` → `BOOK.book_id` |
| BOOK_ISSUE | BOOK_RETURN | 1:1 (at most one return per issue) | `BOOK_RETURN.issue_id` → `BOOK_ISSUE.issue_id` |
| BOOK_RETURN | FINE | 1:1 (optional) | `FINE.return_id` → `BOOK_RETURN.return_id` |

### Relationship explanations

- One category can contain many books, but each book belongs to one category.
- One publisher can publish many books, but each book refers to one publisher.
- BOOK_AUTHOR connects BOOK and AUTHOR to represent their many-to-many relationship.
- One user role can be assigned to many login accounts.
- A member may optionally have one login account.
- One member can have many issue transactions over time.
- One book title can appear in many issue transactions over time.
- Each issue transaction can have at most one return record.
- A return can have a fine record when the book is late; otherwise, it may have no fine record.

## 5. Constraint Types Used in the Design

Constraints are rules applied to table columns to maintain the accuracy and validity of database records.

| Constraint | Purpose | Example |
|---|---|---|
| `PRIMARY KEY` | Uniquely identifies each row. It cannot contain `NULL` values. | `BOOK.book_id` |
| `FOREIGN KEY` | Connects a child table to a parent table and maintains referential integrity. | `BOOK_ISSUE.member_id` references `MEMBER.member_id` |
| `UNIQUE` | Prevents duplicate values in a column or combination of columns. | `BOOK.isbn` |
| `NOT NULL` | Ensures that a column must contain a value. | `MEMBER.email` |
| `CHECK` | Restricts values to a specified condition or range. | `membership_type IN ('STUDENT','FACULTY')` |
| `DEFAULT` | Supplies a value automatically when no value is provided. | `BOOK_ISSUE.issue_date DEFAULT SYSDATE` |
| Composite primary key | Uses two or more columns together to identify a row uniquely. | `BOOK_AUTHOR(book_id, author_id)` |

### Simple examples of constraints

```sql
-- Primary key
book_id NUMBER(6) PRIMARY KEY

-- Not null
title VARCHAR2(150) NOT NULL

-- Unique
isbn VARCHAR2(20) UNIQUE

-- Check
price NUMBER(8,2) CHECK (price >= 0)

-- Default
created_date DATE DEFAULT SYSDATE

-- Foreign key
category_id NUMBER(6),
FOREIGN KEY (category_id) REFERENCES CATEGORY(category_id)
```

These are short column/constraint examples for understanding. Complete `CREATE TABLE` statements and their implementation are part of the next week's SQL DDL work.

## 6. Important Points for Viva

**Question 1: Where is the foreign key placed in a one-to-many relationship?**  
Answer: It is placed in the table on the “many” side. For example, `category_id` is stored in BOOK because one category can have many books.

**Question 2: How is a many-to-many relationship represented in a relational database?**  
Answer: It is represented using a junction table. In this project, BOOK_AUTHOR connects BOOK and AUTHOR.

**Question 3: What is a composite primary key?**  
Answer: A composite primary key is a key formed by combining two or more columns to identify a row uniquely. In BOOK_AUTHOR, `book_id` and `author_id` form the composite primary key.

**Question 4: Why is a foreign key used?**  
Answer: A foreign key connects related tables and helps maintain referential integrity.

**Question 5: Why is the ISBN column unique?**  
Answer: It prevents two book records from having the same ISBN.

**Question 6: Why is `CHECK` used for `membership_type`?**  
Answer: It restricts the membership type to the allowed values `STUDENT` and `FACULTY`.

## 7. Preparation for Week 4

Before starting Week 4:

1. Draw the relational schema or ER diagram on paper or with a tool such as draw.io.
2. Show all eleven tables and their columns.
3. Mark the primary key in each table.
4. Draw arrows from each foreign key to the primary key it references.
5. Identify the junction table used for the many-to-many relationship.
6. Review the constraints that will be used in the `CREATE TABLE` statements.

The schema will be used as the reference for creating the tables with Oracle SQL DDL statements in Week 4.

## Summary

In Week 3, the requirements of the Online Library Management System are converted into a relational database schema containing **eleven tables**. Each table has a defined primary key, and foreign keys connect the related tables. The design uses one-to-one, one-to-many, and many-to-many relationships. Constraints such as `PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE`, `NOT NULL`, `CHECK`, and `DEFAULT` help maintain valid and consistent data.

This relational schema is the blueprint for implementing the database using Oracle SQL DDL statements in Week 4.
