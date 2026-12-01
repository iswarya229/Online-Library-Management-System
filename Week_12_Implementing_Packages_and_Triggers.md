# Week 12 – Implementing Packages and Triggers

**Subject:** RDBMS and Oracle PL/SQL

## Objective

To develop reusable PL/SQL Packages by combining related procedures and functions into a single module and implement Database Triggers to automate INSERT, UPDATE, and DELETE operations while maintaining data consistency, security, and business rules.

## 1. PL/SQL Packages

A package is a database object that groups related procedures, functions, variables, and cursors into a single reusable module.

### Components of a Package

1. **Package Specification** – Declares procedures, functions, and variables.
2. **Package Body** – Contains the actual implementation of procedures and functions.

### Example: Student Management Package

**Package Specification**

```sql
CREATE OR REPLACE PACKAGE student_pkg AS
    PROCEDURE add_student(
        p_id NUMBER,
        p_name VARCHAR2,
        p_mark NUMBER
    );

    FUNCTION get_student_name(
        p_id NUMBER
    ) RETURN VARCHAR2;
END student_pkg;
/
```

**Package Body**

```sql
CREATE OR REPLACE PACKAGE BODY student_pkg AS

    PROCEDURE add_student(
        p_id NUMBER,
        p_name VARCHAR2,
        p_mark NUMBER
    ) AS
    BEGIN
        INSERT INTO student VALUES(p_id, p_name, p_mark);
        DBMS_OUTPUT.PUT_LINE('Student Added Successfully');
    END;

    FUNCTION get_student_name(
        p_id NUMBER
    ) RETURN VARCHAR2 AS
        v_name VARCHAR2(50);
    BEGIN
        SELECT name INTO v_name
        FROM student
        WHERE id = p_id;

        RETURN v_name;
    END;

END student_pkg;
/
```

**Executing Package Members**

```sql
EXEC student_pkg.add_student(101, 'Arun', 85);

SELECT student_pkg.get_student_name(101) FROM dual;
```

## 2. Database Triggers

A trigger is a stored PL/SQL block that automatically executes when a specified database event occurs.

### Types of Triggers

| Trigger Type | Description |
|---|---|
| BEFORE INSERT | Executes before inserting a record |
| AFTER INSERT | Executes after inserting a record |
| BEFORE UPDATE | Executes before updating a record |
| AFTER UPDATE | Executes after updating a record |
| BEFORE DELETE | Executes before deleting a record |
| AFTER DELETE | Executes after deleting a record |

### Example 1: BEFORE INSERT Trigger

Automatically validates student marks before inserting a record.

```sql
CREATE OR REPLACE TRIGGER check_student_mark
BEFORE INSERT ON student
FOR EACH ROW
BEGIN
    IF :NEW.mark < 0 OR :NEW.mark > 100 THEN
        RAISE_APPLICATION_ERROR(-20001, 'Invalid Mark');
    END IF;
END;
/
```

### Example 2: AFTER INSERT Trigger

Displays a message after inserting a student record.

```sql
CREATE OR REPLACE TRIGGER student_insert_msg
AFTER INSERT ON student
FOR EACH ROW
BEGIN
    DBMS_OUTPUT.PUT_LINE('New Student Record Inserted');
END;
/
```

### Example 3: BEFORE UPDATE Trigger

Prevents invalid marks during an update operation.

```sql
CREATE OR REPLACE TRIGGER check_mark_update
BEFORE UPDATE OF mark ON student
FOR EACH ROW
BEGIN
    IF :NEW.mark < 0 OR :NEW.mark > 100 THEN
        RAISE_APPLICATION_ERROR(-20002, 'Invalid Mark Update');
    END IF;
END;
/
```

### Example 4: AFTER DELETE Trigger

Maintains a record of deleted student details.

**Audit Table**

```sql
CREATE TABLE student_delete_log (
    id NUMBER,
    name VARCHAR2(50),
    deleted_date DATE
);
```

**Trigger**

```sql
CREATE OR REPLACE TRIGGER student_delete_audit
AFTER DELETE ON student
FOR EACH ROW
BEGIN
    INSERT INTO student_delete_log
    VALUES (:OLD.id, :OLD.name, SYSDATE);
END;
/
```

## 3. Important Concepts

| Concept | Description |
|---|---|
| `:NEW` | Accesses the new column values |
| `:OLD` | Accesses the existing column values |
| `FOR EACH ROW` | Executes the trigger for every affected row |
| `RAISE_APPLICATION_ERROR` | Generates a user-defined error |
| `SYSDATE` | Returns the current database date and time |
| `DBMS_OUTPUT` | Displays output messages |

## 4. Practical Exercises

1. Create a package named `employee_pkg` containing procedures to insert and display employee details.
2. Create a package containing a function to calculate the total and average marks of a student.
3. Create a BEFORE INSERT trigger to prevent negative employee salaries.
4. Create an AFTER UPDATE trigger to maintain a record of updated employee salaries.
5. Create an AFTER DELETE trigger to store deleted employee details in an audit table.
6. Create a BEFORE UPDATE trigger to prevent students' marks from exceeding 100.
7. Develop a package named `library_pkg` containing procedures to issue and return books.

## 5. Expected Learning Outcomes

After completing this week, students will be able to:

- Understand package specifications and package bodies.
- Develop reusable PL/SQL packages.
- Execute procedures and functions through packages.
- Create BEFORE and AFTER triggers.
- Use `:NEW` and `:OLD` references.
- Implement database auditing and validation.
- Automate database operations using triggers.
