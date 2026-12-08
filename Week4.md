# WEEK 4 -- Creating the Database with SQL DDL

**Topic:** Data Types, PRIMARY KEY, FOREIGN KEY, UNIQUE, CHECK, and NOT
NULL Constraints\
**Case Study:** Online Library Management System\
**Course Code:** 2526K33B

## Introduction

In Week 3, we designed the database schema for the Online Library
Management System. In Week 4, we implement that design in Oracle using
**Data Definition Language (DDL)**.

DDL commands are used to create and modify database structures. In this
week, we create all eleven tables, define suitable data types, apply
integrity constraints, and practise modifying tables after creation.

## 1. Data Definition Language (DDL)

DDL is a group of SQL commands used to define, change, and remove
database objects such as tables.

  -----------------------------------------------------------------------
  Command                             Purpose
  ----------------------------------- -----------------------------------
  `CREATE TABLE`                      Creates a new table with columns,
                                      data types, and constraints.

  `ALTER TABLE`                       Changes the structure of an
                                      existing table.

  `DROP TABLE`                        Removes a table and its data
                                      permanently.

  `TRUNCATE TABLE`                    Removes all rows while keeping the
                                      table structure.

  `RENAME`                            Changes the name of a database
                                      object.
  -----------------------------------------------------------------------

**Important:** Oracle DDL statements perform implicit commits. A
successful DDL operation cannot normally be undone using `ROLLBACK`.

## 2. Oracle Data Types Used in the Schema

  -----------------------------------------------------------------------
  Data type               Description             Usage in the library
                                                  system
  ----------------------- ----------------------- -----------------------
  `VARCHAR2(n)`           Stores variable-length  Names, addresses, email
                          character data up to    addresses, and ISBN
                          `n` characters.         values.

  `NUMBER(p)`             Stores a number with up ID columns such as
                          to `p` digits.          `book_id` and
                                                  `member_id`.

  `NUMBER(p,s)`           Stores a number with    Book prices and fine
                          `p` total digits and    amounts.
                          `s` digits after the    
                          decimal point.          

  `DATE`                  Stores date and time    Date of birth, issue
                          information.            date, due date, and
                                                  return date.
  -----------------------------------------------------------------------

Oracle's `SYSDATE` function returns the current database date and time.

## 3. Table Creation Order

Tables must be created in an order that respects foreign-key
dependencies. A table referenced by a foreign key must exist before the
table containing that foreign key is created.

Create the tables in this order:

1.  `CATEGORY`, `PUBLISHER`, `AUTHOR`, and `USER_ROLE` -- these tables
    do not contain foreign keys.
2.  `BOOK` -- references `CATEGORY` and `PUBLISHER`.
3.  `BOOK_AUTHOR` -- references `BOOK` and `AUTHOR`.
4.  `LIB_USER` -- references `USER_ROLE`.
5.  `MEMBER` -- references `LIB_USER`.
6.  `BOOK_ISSUE` -- references `BOOK` and `MEMBER`.
7.  `BOOK_RETURN` -- references `BOOK_ISSUE`.
8.  `FINE` -- references `BOOK_RETURN`.

## 4. CREATE TABLE Statements

The following SQL statements create the eleven tables used in the Online
Library Management System. Run them in the order shown above.

### 4.1 Lookup Tables

These tables store basic information and do not depend on other tables.

``` sql
CREATE TABLE category (
    category_id NUMBER(6) PRIMARY KEY,
    category_name VARCHAR2(50) NOT NULL UNIQUE,
    description VARCHAR2(200)
);

CREATE TABLE publisher (
    publisher_id NUMBER(6) PRIMARY KEY,
    publisher_name VARCHAR2(100) NOT NULL,
    contact_no VARCHAR2(15),
    address VARCHAR2(200),
    email VARCHAR2(100) UNIQUE
);

CREATE TABLE author (
    author_id NUMBER(6) PRIMARY KEY,
    author_name VARCHAR2(100) NOT NULL,
    biography VARCHAR2(500)
);

CREATE TABLE user_role (
    role_id NUMBER(4) PRIMARY KEY,
    role_name VARCHAR2(30) NOT NULL UNIQUE
);
```

### 4.2 BOOK and BOOK_AUTHOR Tables

The `BOOK` table stores book details. It refers to the category and
publisher tables.

The `BOOK_AUTHOR` table connects books and authors. Its composite
primary key consists of both `book_id` and `author_id`.

``` sql
CREATE TABLE book (
    book_id NUMBER(6) PRIMARY KEY,
    isbn VARCHAR2(20) NOT NULL UNIQUE,
    title VARCHAR2(150) NOT NULL,
    category_id NUMBER(6),
    publisher_id NUMBER(6),
    price NUMBER(8,2) CHECK (price >= 0),
    total_copies NUMBER(4) DEFAULT 1 CHECK (total_copies >= 0),
    available_copies NUMBER(4) CHECK (available_copies >= 0),
    CONSTRAINT fk_book_category
        FOREIGN KEY (category_id) REFERENCES category(category_id),
    CONSTRAINT fk_book_publisher
        FOREIGN KEY (publisher_id) REFERENCES publisher(publisher_id)
);

CREATE TABLE book_author (
    book_id NUMBER(6),
    author_id NUMBER(6),
    CONSTRAINT pk_book_author PRIMARY KEY (book_id, author_id),
    CONSTRAINT fk_ba_book
        FOREIGN KEY (book_id) REFERENCES book(book_id),
    CONSTRAINT fk_ba_author
        FOREIGN KEY (author_id) REFERENCES author(author_id)
);
```

### 4.3 LIB_USER and MEMBER Tables

The `LIB_USER` table stores login details and the user's role. The
`MEMBER` table stores library member information and can link a member
to a user account.

``` sql
CREATE TABLE lib_user (
    user_id NUMBER(6) PRIMARY KEY,
    username VARCHAR2(30) NOT NULL UNIQUE,
    password VARCHAR2(100) NOT NULL,
    role_id NUMBER(4),
    email VARCHAR2(100) UNIQUE,
    created_date DATE DEFAULT SYSDATE,
    CONSTRAINT fk_user_role
        FOREIGN KEY (role_id) REFERENCES user_role(role_id)
);

CREATE TABLE member (
    member_id NUMBER(6) PRIMARY KEY,
    member_name VARCHAR2(100) NOT NULL,
    dob DATE,
    address VARCHAR2(200),
    phone VARCHAR2(15),
    email VARCHAR2(100) NOT NULL UNIQUE,
    membership_date DATE DEFAULT SYSDATE,
    membership_type VARCHAR2(20)
        CHECK (membership_type IN ('STUDENT', 'FACULTY')),
    user_id NUMBER(6),
    CONSTRAINT fk_member_user
        FOREIGN KEY (user_id) REFERENCES lib_user(user_id)
);
```

### 4.4 BOOK_ISSUE, BOOK_RETURN, and FINE Tables

These tables maintain the book borrowing, return, and fine details.

``` sql
CREATE TABLE book_issue (
    issue_id NUMBER(8) PRIMARY KEY,
    book_id NUMBER(6) NOT NULL,
    member_id NUMBER(6) NOT NULL,
    issue_date DATE DEFAULT SYSDATE NOT NULL,
    due_date DATE NOT NULL,
    status VARCHAR2(15) DEFAULT 'ISSUED'
        CHECK (status IN ('ISSUED', 'RETURNED')),
    CONSTRAINT fk_issue_book
        FOREIGN KEY (book_id) REFERENCES book(book_id),
    CONSTRAINT fk_issue_member
        FOREIGN KEY (member_id) REFERENCES member(member_id)
);

CREATE TABLE book_return (
    return_id NUMBER(8) PRIMARY KEY,
    issue_id NUMBER(8) NOT NULL UNIQUE,
    return_date DATE DEFAULT SYSDATE NOT NULL,
    CONSTRAINT fk_return_issue
        FOREIGN KEY (issue_id) REFERENCES book_issue(issue_id)
);

CREATE TABLE fine (
    fine_id NUMBER(8) PRIMARY KEY,
    return_id NUMBER(8) NOT NULL UNIQUE,
    fine_amount NUMBER(6,2) DEFAULT 0 CHECK (fine_amount >= 0),
    payment_status VARCHAR2(10) DEFAULT 'UNPAID'
        CHECK (payment_status IN ('PAID', 'UNPAID')),
    payment_date DATE,
    CONSTRAINT fk_fine_return
        FOREIGN KEY (return_id) REFERENCES book_return(return_id)
);
```

## 5. Constraints Used in the Tables

Constraints are rules applied to table columns to maintain accurate and
valid data.

  --------------------------------------------------------------------------------------------------------------
  Constraint              Purpose                 Example from this database
  ----------------------- ----------------------- --------------------------------------------------------------
  `PRIMARY KEY`           Uniquely identifies     `book_id NUMBER(6) PRIMARY KEY`
                          each row. It does not   
                          allow duplicate or NULL 
                          values.                 

  `FOREIGN KEY`           Connects two tables and `FOREIGN KEY (category_id) REFERENCES category(category_id)`
                          maintains referential   
                          integrity.              

  `UNIQUE`                Prevents duplicate      `isbn VARCHAR2(20) UNIQUE`
                          values in a column or   
                          column combination.     

  `CHECK`                 Allows only values that `CHECK (price >= 0)`
                          satisfy a specified     
                          condition.              

  `NOT NULL`              Requires a value to be  `title VARCHAR2(150) NOT NULL`
                          entered for the column. 
  --------------------------------------------------------------------------------------------------------------

**Note:** A primary key is unique and cannot be NULL. A foreign key
value must match a referenced key value, unless the foreign-key column
is NULL and has not been declared `NOT NULL`.

## 6. Modifying Tables with ALTER TABLE

The `ALTER TABLE` command is used to change the structure of an existing
table. It can add a column, modify a column, or add or remove a
constraint.

### 6.1 Add a New Column

``` sql
ALTER TABLE member
ADD (mobile_alt VARCHAR2(15));
```

This adds a new column named `mobile_alt` to the `member` table.

### 6.2 Modify an Existing Column

``` sql
ALTER TABLE book
MODIFY (title VARCHAR2(200));
```

This increases the allowed size of the `title` column to 200 characters.

### 6.3 Add a Constraint

``` sql
ALTER TABLE fine
ADD CONSTRAINT chk_fine_amount
CHECK (fine_amount >= 0);
```

This ensures that the fine amount is not negative.

### 6.4 Drop a Constraint

``` sql
ALTER TABLE member
DROP CONSTRAINT fk_member_user;
```

This removes the foreign-key constraint named `fk_member_user`.

### 6.5 Rename a Table

``` sql
RENAME lib_user TO app_user;
```

This changes the table name from `lib_user` to `app_user`. If you run
this statement, remember that later scripts referring to `lib_user` must
be updated accordingly.

## 7. DROP TABLE and TRUNCATE TABLE

### 7.1 TRUNCATE TABLE

``` sql
TRUNCATE TABLE book_issue;
```

-   Removes all rows from the `book_issue` table.
-   Keeps the table structure and its columns.
-   Is a DDL operation in Oracle and cannot normally be rolled back.

### 7.2 DROP TABLE

``` sql
DROP TABLE fine;
```

-   Removes the table structure and its data.
-   The table is no longer available in the database after it is
    dropped.

If another table has a foreign key referencing the table being dropped,
Oracle may prevent the operation. The `CASCADE CONSTRAINTS` option can
remove the dependent referential constraints:

``` sql
DROP TABLE book_return CASCADE CONSTRAINTS;
```

Use `DROP` and `TRUNCATE` carefully because they are DDL operations.

## 8. Difference Between DELETE, TRUNCATE, and DROP

  -----------------------------------------------------------------------
  Feature           DELETE            TRUNCATE          DROP
  ----------------- ----------------- ----------------- -----------------
  SQL category      DML               DDL               DDL

  What it removes   Selected rows or  All rows          Entire table
                    all rows                            structure and its
                                                        data

  `WHERE` condition Supported         Not supported     Not supported

  Table structure   Retained          Retained          Removed

  Rollback in       Can be rolled     Cannot normally   Cannot normally
  Oracle            back before       be rolled back    be rolled back
                    commit                              
  -----------------------------------------------------------------------

**Remember:** - Use `DELETE` when you want to remove selected rows or
remove rows while keeping the table. - Use `TRUNCATE` when you want to
remove every row but keep the table structure. - Use `DROP` when you
want to remove the table itself.

## 9. Verifying the Tables

After creating a table, use the following command in SQL\*Plus or Oracle
SQL Developer to view its structure:

``` sql
DESC table_name;
```

For example:

``` sql
DESC book;
DESC member;
DESC book_issue;
```

Check that the column names and data types match the intended design.
You can also inspect the constraints and confirm that the foreign-key
references were created successfully.

## 10. Important Points to Remember

1.  DDL commands define or modify database structures.
2.  `CREATE TABLE` is used to create a table.
3.  Choose suitable data types for every column.
4.  A primary key uniquely identifies each record.
5.  A foreign key establishes a relationship between tables.
6.  `UNIQUE` prevents duplicate values.
7.  `CHECK` validates values against a condition.
8.  `NOT NULL` ensures that a column must contain a value.
9.  Create parent tables before child tables that reference them.
10. Use `ALTER TABLE` to modify an existing table.
11. `TRUNCATE` removes all rows but keeps the table structure.
12. `DROP` removes the complete table.

## Summary

In Week 4, the Week 3 database design was implemented in Oracle using
SQL DDL. Eleven tables were created for the Online Library Management
System. Suitable Oracle data types and constraints---including
`PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE`, `CHECK`, and `NOT NULL`---were
applied to maintain data integrity.

The week also covered how to modify tables using `ALTER TABLE`, remove
rows using `TRUNCATE`, and remove tables using `DROP`. The next step is
to insert and manage records in these tables using Data Manipulation
Language (DML).
