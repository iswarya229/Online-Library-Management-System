# WEEK 5 -- Populating and Maintaining the Database with DML

**Topic:** INSERT, UPDATE, and DELETE while Preserving Referential
Integrity\
**Case Study:** Online Library Management System

## Introduction

In Week 4, we created the tables for the Online Library Management
System. In Week 5, we populate those tables with sample data and
practise the three main Data Manipulation Language (DML) commands:
`INSERT`, `UPDATE`, and `DELETE`.

Unlike DDL commands, DML changes are not automatically committed in
Oracle. Changes remain pending until `COMMIT` is issued. Before
committing, they can be cancelled using `ROLLBACK`.

This week also explains how foreign-key constraints protect the database
from inconsistent data changes.

## 1. Populating Tables with INSERT

The `INSERT` statement is used to add new records to a table.

### Syntax

``` sql
INSERT INTO table_name (column1, column2, ...)
VALUES (value1, value2, ...);
```

Rows must be inserted in parent-first order. A parent record must exist
before a child record can refer to it through a foreign key.

### 1.1 Inserting Records into Lookup Tables

The lookup tables do not depend on other tables, so they are populated
first.

``` sql
-- Insert records into CATEGORY
INSERT INTO category VALUES (1, 'Fiction', 'Novels and short stories');
INSERT INTO category VALUES (2, 'Science', 'Physics, chemistry, biology');
INSERT INTO category VALUES (3, 'Computer Science', 'Programming and databases');

-- Insert records into PUBLISHER
INSERT INTO publisher VALUES
(1, 'Penguin Books', '011-4522100', 'New Delhi', 'contact@penguin.com');

INSERT INTO publisher VALUES
(2, 'Pearson Education', '022-6112400', 'Chennai', 'info@pearson.com');

-- Insert records into AUTHOR
INSERT INTO author VALUES
(1, 'R.K. Narayan', 'Indian author known for Malgudi Days.');

INSERT INTO author VALUES
(2, 'Elmasri & Navathe', 'Authors of Fundamentals of Database Systems.');

-- Insert records into USER_ROLE
INSERT INTO user_role VALUES (1, 'ADMIN');
INSERT INTO user_role VALUES (2, 'LIBRARIAN');
INSERT INTO user_role VALUES (3, 'MEMBER');
```

### 1.2 Inserting Records into BOOK and BOOK_AUTHOR

The `BOOK` table stores book details. The `BOOK_AUTHOR` table connects
each book with its author.

``` sql
-- Insert records into BOOK
INSERT INTO book VALUES
(101, '9780143039646', 'Malgudi Days', 1, 1, 250.00, 5, 5);

INSERT INTO book VALUES
(102, '9780133970777', 'Fundamentals of Database Systems', 3, 2, 899.00, 3, 3);

INSERT INTO book VALUES
(103, '9780140283340', 'The Guide', 1, 1, 220.00, 4, 4);

-- Link books with their authors
INSERT INTO book_author VALUES (101, 1);
INSERT INTO book_author VALUES (103, 1);
INSERT INTO book_author VALUES (102, 2);
```

### 1.3 Inserting Records into LIB_USER and MEMBER

The `LIB_USER` table stores user login details. The `MEMBER` table
stores library member information.

``` sql
-- Insert records into LIB_USER
INSERT INTO lib_user VALUES
(1, 'admin', 'admin@123', 1, 'admin@library.edu', SYSDATE);

INSERT INTO lib_user VALUES
(2, 'lib_anitha', 'lib@321', 2, 'anitha@library.edu', SYSDATE);

INSERT INTO lib_user VALUES
(3, 'stud_ravi', 'ravi@456', 3, 'ravi@student.edu', SYSDATE);

-- Insert records into MEMBER
INSERT INTO member (
    member_id, member_name, dob, address, phone, email,
    membership_date, membership_type, user_id
)
VALUES (
    201, 'Ravi Kumar', DATE '2004-05-12', 'Erode, TN', '9876543210',
    'ravi@student.edu', SYSDATE, 'STUDENT', 3
);

INSERT INTO member (
    member_id, member_name, dob, address, phone, email,
    membership_date, membership_type, user_id
)
VALUES (
    202, 'Dr. Meena S', DATE '1980-09-03', 'Erode, TN', '9876501234',
    'meena@faculty.edu', SYSDATE, 'FACULTY', NULL
);
```

### 1.4 Inserting Records into BOOK_ISSUE, BOOK_RETURN, and FINE

These tables store information about book issues, returns, and fines.
They are populated after their parent records have been inserted.

``` sql
-- Insert records into BOOK_ISSUE
INSERT INTO book_issue
    (issue_id, book_id, member_id, issue_date, due_date, status)
VALUES
    (5001, 101, 201, SYSDATE - 10, SYSDATE - 3, 'RETURNED');

INSERT INTO book_issue
    (issue_id, book_id, member_id, issue_date, due_date, status)
VALUES
    (5002, 102, 202, SYSDATE - 5, SYSDATE + 9, 'ISSUED');

-- Book 101 was returned two days late
INSERT INTO book_return VALUES (7001, 5001, SYSDATE - 1);

-- Insert a fine record
INSERT INTO fine VALUES (9001, 7001, 20.00, 'UNPAID', NULL);

-- Save all the INSERT operations
COMMIT;
```

**Explanation:** - `SYSDATE` returns the current database date and
time. - `SYSDATE - 10` represents a date ten days before the current
date. - `SYSDATE + 9` represents a date nine days after the current
date. - `COMMIT` makes the inserted records permanent. - Before
`COMMIT`, the changes can still be undone using `ROLLBACK`.

## 2. Modifying Data with UPDATE

The `UPDATE` statement is used to change existing records in a table.

### Syntax

``` sql
UPDATE table_name
SET column1 = value1,
    column2 = value2
WHERE condition;
```

The `WHERE` clause identifies which rows must be updated. If the `WHERE`
clause is omitted, every row in the table will be updated.

### Examples

**2.1 Mark a fine as paid**

``` sql
UPDATE fine
SET payment_status = 'PAID',
    payment_date = SYSDATE
WHERE fine_id = 9001;
```

This changes the payment status of fine number 9001 to `PAID` and
records the payment date.

**2.2 Reduce available copies when a book is issued**

``` sql
UPDATE book
SET available_copies = available_copies - 1
WHERE book_id = 102;
```

This reduces the available copies of book 102 by one.

**2.3 Increase available copies when a book is returned**

``` sql
UPDATE book
SET available_copies = available_copies + 1
WHERE book_id = 101;
```

This increases the available copies of book 101 by one.

**2.4 Correct a member's phone number**

``` sql
UPDATE member
SET phone = '9998887770'
WHERE member_id = 201;
```

This changes the phone number of member 201.

``` sql
COMMIT;
```

**Important:** In this database, `available_copies` is updated manually
when a book is issued or returned. The original notes explain that this
process can be automated later using a database trigger.

## 3. Removing Data with DELETE

The `DELETE` statement is used to remove records from a table. It
removes rows but does not remove the table structure.

### Syntax

``` sql
DELETE FROM table_name
WHERE condition;
```

The `WHERE` clause specifies which rows should be deleted. If it is
omitted, all rows in the table are deleted.

### Example

``` sql
DELETE FROM book_author
WHERE book_id = 103
  AND author_id = 1;

COMMIT;
```

This deletes the author-book relationship for book 103 and author 1.

## 3.1 Referential Integrity Blocks Unsafe Deletes

A foreign key connects a child table to a parent table. Oracle does not
normally allow a parent row to be deleted while child records still
refer to it.

This rule is called **referential integrity**. It prevents orphan
records, which are child records that refer to a parent record that no
longer exists.

### Example of an Invalid Delete

``` sql
-- Attempt to delete a member who still has issue records
DELETE FROM member
WHERE member_id = 201;
```

Oracle rejects this operation because the member is still referenced by
a record in `BOOK_ISSUE`. The error is:

``` text
ORA-02292: integrity constraint violated - child record found
```

### Correct Method 1: Delete Child Records First

Delete dependent records in reverse dependency order. In other words,
delete child records before deleting their parent record.

``` sql
-- Delete fines linked to returns for this member's issues
DELETE FROM fine
WHERE return_id IN (
    SELECT return_id
    FROM book_return
    WHERE issue_id IN (
        SELECT issue_id
        FROM book_issue
        WHERE member_id = 201
    )
);

-- Delete the related return records
DELETE FROM book_return
WHERE issue_id IN (
    SELECT issue_id
    FROM book_issue
    WHERE member_id = 201
);

-- Delete the issue records
DELETE FROM book_issue
WHERE member_id = 201;

-- Finally, delete the member
DELETE FROM member
WHERE member_id = 201;

COMMIT;
```

**Explanation:** The fine records are deleted first, followed by return
records, issue records, and finally the member record.

### Correct Method 2: Use ON DELETE CASCADE

Another option is to define a foreign key using `ON DELETE CASCADE`.
This automatically deletes dependent child records when the referenced
parent record is deleted.

``` sql
-- Remove the existing foreign-key constraint
ALTER TABLE book_issue
DROP CONSTRAINT fk_issue_member;

-- Add the foreign key with ON DELETE CASCADE
ALTER TABLE book_issue
ADD CONSTRAINT fk_issue_member
FOREIGN KEY (member_id)
REFERENCES member(member_id)
ON DELETE CASCADE;
```

**Explanation:** - The existing foreign-key constraint is removed. - A
new foreign-key constraint is created with `ON DELETE CASCADE`. - When a
member is deleted, the related rows in `BOOK_ISSUE` are automatically
deleted.

**Important:** `ON DELETE CASCADE` must be used carefully in a library
system. Deleting a member could automatically remove their borrowing
records. The original notes recommend the manual children-first method,
or blocking the delete until outstanding issues are resolved, as a safer
choice for `MEMBER` and `BOOK`.

## 4. Maintaining Database Integrity During DML

Follow these practices to keep the database accurate and consistent:

1.  **Insert parent records first:** A parent record must exist before a
    child record can reference it.
2.  **Delete child records first:** Remove dependent records before
    deleting their parent record.
3.  **Use COMMIT carefully:** Use `COMMIT` after a related group of
    INSERT, UPDATE, or DELETE statements has been checked.
4.  **Use ROLLBACK when necessary:** If a mistake is found before
    committing, use `ROLLBACK` to undo pending DML changes.
5.  **Use constraints for validation:** `CHECK` and `UNIQUE` constraints
    help prevent invalid or duplicate data. For example, the
    `payment_status` column accepts only `PAID` or `UNPAID`.
6.  **Update related values consistently:** Values such as
    `available_copies` must be updated through a consistent process. The
    original notes introduce triggers in a later part of the course as a
    way to automate this task.

### Important Viva Question: Why Does DELETE Fail with ORA-02292?

**Answer:** The delete fails because a child table contains a
foreign-key reference to the parent record being deleted. Oracle blocks
the operation to preserve referential integrity. Delete the dependent
child records first, or use an appropriate `ON DELETE CASCADE`
constraint if that behaviour is intended.

### Practical Exercise

1.  Populate your own copy of all eleven tables with at least three to
    five records in each table.
2.  Try to delete a `CATEGORY` or `PUBLISHER` record that is referenced
    by a row in the `BOOK` table.
3.  Observe and record the Oracle error message.
4.  Use the correct method to resolve the dependency before attempting
    the delete again.

## 5. Difference Between DML and DDL

  -----------------------------------------------------------------------
  Feature                 DML (Week 5)            DDL (Week 4)
  ----------------------- ----------------------- -----------------------
  Full form               Data Manipulation       Data Definition
                          Language                Language

  Main purpose            Manipulates records in  Defines or changes
                          tables                  database structures

  Examples                `INSERT`, `UPDATE`,     `CREATE`, `ALTER`,
                          `DELETE`                `DROP`, `TRUNCATE`

  Transaction behaviour   Changes remain pending  DDL operations perform
  in Oracle               until `COMMIT`          implicit commits

  Rollback                Pending DML changes can DDL changes cannot
                          be undone using         normally be undone
                          `ROLLBACK`              using `ROLLBACK`
  -----------------------------------------------------------------------

## 6. Important Points to Remember

1.  `INSERT` adds new records to a table.
2.  `UPDATE` modifies existing records.
3.  `DELETE` removes records from a table.
4.  Always use a suitable `WHERE` clause with `UPDATE` and `DELETE`.
5.  Insert parent records before child records.
6.  Delete child records before parent records when foreign-key
    references exist.
7.  `COMMIT` saves pending DML changes permanently.
8.  `ROLLBACK` cancels pending DML changes before they are committed.
9.  Foreign keys maintain referential integrity.
10. `ORA-02292` indicates that a child record is preventing the deletion
    of a referenced parent record.
11. `ON DELETE CASCADE` automatically removes dependent child rows, so
    it must be used carefully.
12. The `available_copies` value is updated manually in the examples in
    this week.

## Summary

In Week 5, the Online Library Management System was populated with
sample records using the `INSERT` command. Existing records were
modified using `UPDATE`, and unwanted records were removed using
`DELETE`.

The week also explained how foreign-key constraints protect the database
by preventing the deletion of parent records that are still referenced
by child records. Two approaches were covered: deleting child records
first and using `ON DELETE CASCADE`.

Finally, the difference between `COMMIT` and `ROLLBACK` was explained.
With the database now populated and maintained using DML, the next week
moves on to retrieving data using SQL functions, operators, and joins.
