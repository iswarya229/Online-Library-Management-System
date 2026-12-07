# Week 13 – Integrating the Database System

**Subject:** RDBMS and Oracle PL/SQL

## Objective

To integrate all developed database components, including Oracle tables, SQL queries, PL/SQL programs, procedures, functions, packages, triggers, and user management, into a complete Online Library Management System. Students will verify that all modules work together as a fully functional database application.

## 1. Introduction to Database Integration

Database integration is the process of combining different database objects, programming components, and security features into a single working application.

In the Online Library Management System, database integration connects book management, member management, issue management, return management, fine calculation, and user access control.

### Components of Integration

1. Database Tables and Relationships
2. SQL Queries and Joins
3. PL/SQL Programs
4. Stored Procedures
5. Functions
6. Cursors
7. Exception Handling
8. Packages
9. Triggers
10. Database Users and Privileges

## 2. Database Structure

The Online Library Management System contains the following major tables.

| Table | Purpose |
|---|---|
| BOOK | Stores book details, prices, and available copies. |
| MEMBER | Stores registered library members. |
| AUTHOR | Stores author information. |
| CATEGORY | Stores book categories. |
| PUBLISHER | Stores publisher details. |
| BOOK_ISSUE | Stores book issue transactions. |
| BOOK_RETURN | Stores book return and fine details. |

### View Existing Tables

```sql
SELECT TABLE_NAME
FROM USER_TABLES
ORDER BY TABLE_NAME;
```

### Verify Table Structure

```sql
DESC BOOK;
```

```sql
DESC MEMBER;
```

```sql
DESC BOOK_ISSUE;
```

```sql
DESC BOOK_RETURN;
```

## 3. Integrating SQL Operations

SQL queries are used to perform basic database operations.

### Insert a Book

```sql
INSERT INTO BOOK
VALUES (501, 'ISBN501', 'Oracle PL/SQL', 1, 2, 1, 650, 10, 10);
```

### Display Books

```sql
SELECT * FROM BOOK;
```

### Update Book Price

```sql
UPDATE BOOK
SET PRICE = 700
WHERE BOOK_ID = 501;
```

### Search Books by Category

```sql
SELECT B.BOOK_ID, B.TITLE, C.CATEGORY_NAME
FROM BOOK B
JOIN CATEGORY C ON B.CATEGORY_ID = C.CATEGORY_ID;
```

### Display Available Books

```sql
SELECT BOOK_ID, TITLE, AVAILABLE_COPIES
FROM BOOK
WHERE AVAILABLE_COPIES > 0;
```

**Explanation:** SQL operations are integrated into the system to insert, modify, retrieve, and manage library information.

## 4. Integrating PL/SQL Procedures

Procedures perform reusable database operations.

### Example: Book Details Procedure

```sql
CREATE OR REPLACE PROCEDURE DISPLAY_BOOK(P_ID NUMBER)
AS
BEGIN
    FOR R IN (
        SELECT BOOK_ID, TITLE, PRICE
        FROM BOOK
        WHERE BOOK_ID = P_ID
    )
    LOOP
        DBMS_OUTPUT.PUT_LINE('Book ID: ' || R.BOOK_ID);
        DBMS_OUTPUT.PUT_LINE('Book Name: ' || R.TITLE);
        DBMS_OUTPUT.PUT_LINE('Price: ' || R.PRICE);
    END LOOP;
END;
/
```

### Execute Procedure

```sql
EXEC DISPLAY_BOOK(501);
```

**Explanation:** The procedure retrieves the selected book details and displays them using PL/SQL output statements.

## 5. Integrating Functions

Functions perform calculations and return values.

### Example: Fine Calculation Function

```sql
CREATE OR REPLACE FUNCTION CALCULATE_FINE(P_DAYS NUMBER)
RETURN NUMBER
AS
BEGIN
    RETURN GREATEST(P_DAYS, 0) * 5;
END;
/
```

### Execute Function

```sql
SELECT CALCULATE_FINE(5) AS FINE_AMOUNT
FROM DUAL;
```

**Expected Output:** 25

**Explanation:** The function calculates a fine of ₹5 per overdue day and returns the calculated amount.

## 6. Integrating Packages

Packages group related procedures and functions into reusable modules.

### Example: Execute Existing BOOK_PKG

```sql
EXEC BOOK_PKG.ADD_BOOK(601, 'Database Systems', 550);
```

### Retrieve Book Name Using Package Function

```sql
SELECT BOOK_PKG.GET_BOOK_NAME(601)
FROM DUAL;
```

**Explanation:** The package provides a common interface for executing book-related operations.

## 7. Integrating Triggers

Triggers automate database operations.

### Example: Validate Book Price

```sql
CREATE OR REPLACE TRIGGER CHECK_BOOK_PRICE
BEFORE INSERT ON BOOK
FOR EACH ROW
BEGIN
    IF :NEW.PRICE <= 0 THEN
        RAISE_APPLICATION_ERROR(-20001, 'Invalid book price');
    END IF;
END;
/
```

**Explanation:** The trigger automatically validates the book price before inserting a new book record.

## 8. Integrating Database User Management

Database user management provides controlled access to the library database.

### Create Library User

```sql
CREATE USER LIBRARY IDENTIFIED BY library123;
```

### Grant Basic Privileges

```sql
GRANT CREATE SESSION, CREATE TABLE, CREATE PROCEDURE, CREATE TRIGGER TO LIBRARY;
```

### Grant Object Privileges

```sql
GRANT SELECT, INSERT, UPDATE, DELETE ON BOOK TO LIBRARY;
```

### Verify Users

```sql
SELECT USERNAME
FROM ALL_USERS
WHERE USERNAME = 'LIBRARY';
```

**Explanation:**

- `CREATE USER` creates a database account.
- `CREATE SESSION` allows the user to connect.
- `CREATE TABLE` allows table creation.
- `CREATE PROCEDURE` allows procedure and function creation.
- `CREATE TRIGGER` allows trigger creation on eligible tables owned by the user.
- Object privileges control access to database tables.

**Note:** Create application tables and triggers under the application schema, not SYS. Grant only the privileges required for the application.

## 9. Complete Library Workflow

1. Database User Login
2. Book and Member Registration
3. Book Issue
4. Availability and Status Updates
5. Book Return and Fine Calculation
6. Transaction Verification and Reports

## 10. System Testing and Verification

| Test | Expected Result |
|---|---|
| Add a book | Book record inserted successfully. |
| Register a member | Member details stored. |
| Search books | Matching book details displayed. |
| Issue a book | Issue record created and stock updated. |
| Return a book | Return record created and issue status updated. |
| Calculate fine | Correct fine amount returned. |
| Execute package | Related procedure or function executes successfully. |
| Trigger validation | Invalid data rejected automatically. |
| User login | Authorized user connects successfully. |
| Privilege verification | User can perform permitted operations only. |

## 11. Practical Exercises

1. Integrate all existing library database tables and relationships.
2. Execute SQL queries for book and member management.
3. Integrate procedures for issuing and returning books.
4. Integrate functions for calculating overdue fines.
5. Execute package procedures and functions.
6. Verify triggers for stock management and data validation.
7. Create application users and grant appropriate privileges.
8. Test the complete book issue and return workflow.
9. Verify database consistency after each operation.
10. Generate reports for available books, issued books, overdue books, and members.

## 12. Learning Outcomes

After completing this practical session, students will be able to:

1. Integrate multiple database objects into a complete application.
2. Combine SQL and PL/SQL components effectively.
3. Execute procedures, functions, and packages.
4. Automate operations using database triggers.
5. Manage database users and privileges.
6. Test database transactions and verify consistency.
7. Develop and demonstrate a complete Online Library Management System.

## Conclusion

Database integration combines tables, SQL queries, PL/SQL programs, procedures, functions, packages, triggers, and user management into a unified application. Through this practical session, students gain experience in developing, testing, validating, and demonstrating a complete Online Library Management System.

**Final Practical Task:** Demonstrate the complete Online Library Management System, including user login, book registration, member registration, book issue, fine calculation, book return, stock verification, and report generation.
