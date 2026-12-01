# **Week 12 – Implementing Packages and Triggers**

**Subject:** RDBMS and Oracle PL/SQL

## **Objective**

To develop reusable PL/SQL Packages by combining related procedures and functions into a single module and implement Database Triggers to automate INSERT, UPDATE, and DELETE operations while maintaining data consistency, security, and business rules.

## **1. PL/SQL Packages**

A package is a database object that groups related procedures, functions, variables, and cursors into a single reusable module.

### **Components of a Package**

1. **Package Specification** – Declares procedures, functions, and variables.
2. **Package Body** – Contains the actual implementation of procedures and functions.

### **Example: Student Management Package**

**Package Specification**

```
CREATE OR REPLACE PACKAGE student_pkg AS
    PROCEDURE add_student(
        p_id NUMBER,
        p_name VARCHAR2,
        p_mark NUMBER
    );

    PROCEDURE update_mark(
        p_id NUMBER,
        p_mark NUMBER
    );

    FUNCTION get_mark(
        p_id NUMBER
    ) RETURN NUMBER;
END student_pkg;
/
```

**Explanation:**

- `CREATE OR REPLACE PACKAGE` creates a new package or replaces an existing package.
- `student_pkg` is the package name.
- `add_student` is used to insert a new student record.
- `update_mark` is used to update a student's mark.
- `get_mark` returns the mark of a particular student.
- The package specification contains only declarations, not the actual implementation.

**Package Body**

```
CREATE OR REPLACE PACKAGE BODY student_pkg AS

    PROCEDURE add_student(
        p_id NUMBER,
        p_name VARCHAR2,
        p_mark NUMBER
    ) AS
    BEGIN
        INSERT INTO student VALUES(p_id, p_name, p_mark);
        DBMS_OUTPUT.PUT_LINE('Student added successfully');
    END add_student;

    PROCEDURE update_mark(
        p_id NUMBER,
        p_mark NUMBER
    ) AS
    BEGIN
        UPDATE student
        SET mark = p_mark
        WHERE id = p_id;

        DBMS_OUTPUT.PUT_LINE('Student mark updated successfully');
    END update_mark;

    FUNCTION get_mark(
        p_id NUMBER
    ) RETURN NUMBER AS
        v_mark NUMBER;
    BEGIN
        SELECT mark INTO v_mark
        FROM student
        WHERE id = p_id;

        RETURN v_mark;
    END get_mark;

END student_pkg;
/
```

**Explanation:**

- `CREATE OR REPLACE PACKAGE BODY` creates the implementation of the package.
- The `add_student` procedure inserts student details into the table.
- The `update_mark` procedure modifies the mark of an existing student.
- The `get_mark` function retrieves and returns the mark of a student.
- `DBMS_OUTPUT.PUT_LINE` displays a message after executing an operation.
- `SELECT INTO` retrieves a value from a table and stores it in a variable.
- `RETURN` sends the result back from the function.

### **Executing Package Procedures and Functions**

**1. Insert a Student**

```
BEGIN
    student_pkg.add_student(101, 'Arun', 85);
END;
/
```

**2. Update Student Mark**

```
BEGIN
    student_pkg.update_mark(101, 95);
END;
/
```

**3. Retrieve Student Mark**

```
DECLARE
    v_result NUMBER;
BEGIN
    v_result := student_pkg.get_mark(101);
    DBMS_OUTPUT.PUT_LINE('Student Mark: ' || v_result);
END;
/
```

**4. View Package Details**

```
SELECT OBJECT_NAME, OBJECT_TYPE, STATUS
FROM USER_OBJECTS
WHERE OBJECT_NAME = 'STUDENT_PKG';
```

**Output:** The package specification and package body should appear as valid database objects.

## **2. Database Triggers**

A trigger is a stored PL/SQL block that automatically executes when a specified database event occurs.

Triggers are commonly used to maintain data consistency, enforce business rules, validate records, and maintain audit information.

### **Types of Triggers**

| Trigger Type  | Description                         |
| ------------- | ----------------------------------- |
| BEFORE INSERT | Executes before inserting a record. |
| AFTER INSERT  | Executes after inserting a record.  |
| BEFORE UPDATE | Executes before updating a record.  |
| AFTER UPDATE  | Executes after updating a record.   |
| BEFORE DELETE | Executes before deleting a record.  |
| AFTER DELETE  | Executes after deleting a record.   |

### **General Syntax**

```
CREATE OR REPLACE TRIGGER trigger_name
BEFORE OR AFTER INSERT OR UPDATE OR DELETE
ON table_name
FOR EACH ROW
BEGIN
    -- Trigger statements
END;
/
```

**Explanation:**

- `CREATE OR REPLACE TRIGGER` creates or replaces a trigger.
- `trigger_name` specifies the name of the trigger.
- `BEFORE` executes the trigger before the database operation.
- `AFTER` executes the trigger after the database operation.
- `INSERT`, `UPDATE`, and `DELETE` specify the events that activate the trigger.
- `ON table_name` specifies the table associated with the trigger.
- `FOR EACH ROW` executes the trigger once for every affected row.
- `BEGIN` and `END` define the PL/SQL block.

### **Important Trigger Variables**

Oracle provides two special variables to access record values inside row-level triggers.

| Variable | Description                                           |
| -------- | ----------------------------------------------------- |
| `:OLD`   | Accesses the existing values before UPDATE or DELETE. |
| `:NEW`   | Accesses the new values during INSERT or UPDATE.      |

Examples:

- `:NEW.mark` – New mark value.
- `:OLD.mark` – Previous mark value.
- `:OLD.id` – Existing student ID.
- `:NEW.id` – New student ID.

## **3. Implementing INSERT Triggers**

An INSERT trigger automatically executes whenever a new record is inserted into a table.

### **Example: BEFORE INSERT Trigger**

**Objective:** Prevent students from entering negative marks or marks greater than 100.

```
CREATE OR REPLACE TRIGGER check_student_mark
BEFORE INSERT
ON student
FOR EACH ROW
BEGIN
    IF :NEW.mark < 0 OR :NEW.mark > 100 THEN
        RAISE_APPLICATION_ERROR(-20001, 'Invalid mark');
    END IF;
END;
/
```

**Explanation:**

- The trigger executes before inserting a student record.
- `:NEW.mark` accesses the mark value being inserted.
- The `IF` condition checks whether the mark is outside the permitted range.
- `RAISE_APPLICATION_ERROR` displays a custom error message and prevents the invalid record from being inserted.
- `-20001` is a user-defined Oracle error number.

**Testing the Trigger**

Valid insertion:

```
INSERT INTO student VALUES(102, 'Kumar', 90);
```

Invalid insertion:

```
INSERT INTO student VALUES(103, 'Ravi', 150);
```

**Expected Result:** The second statement displays the error message `Invalid mark`.

### **Example: AFTER INSERT Trigger**

**Objective:** Display a message after inserting a student record.

```
CREATE OR REPLACE TRIGGER student_insert_msg
AFTER INSERT
ON student
FOR EACH ROW
BEGIN
    DBMS_OUTPUT.PUT_LINE('New student inserted: ' || :NEW.name);
END;
/
```

**Explanation:**

- The trigger executes after a successful INSERT operation.
- `:NEW.name` retrieves the name of the newly inserted student.
- `DBMS_OUTPUT.PUT_LINE` displays the inserted student's name.

**Testing**

```
INSERT INTO student VALUES(104, 'Priya', 88);
```

## **4. Implementing UPDATE Triggers**

An UPDATE trigger executes automatically whenever an existing record is modified.

### **Example: BEFORE UPDATE Trigger**

**Objective:** Prevent a student's mark from being reduced.

```
CREATE OR REPLACE TRIGGER check_mark_update
BEFORE UPDATE OF mark
ON student
FOR EACH ROW
BEGIN
    IF :NEW.mark < :OLD.mark THEN
        RAISE_APPLICATION_ERROR(-20002, 'Mark cannot be reduced');
    END IF;
END;
/
```

**Explanation:**

- `BEFORE UPDATE OF mark` executes before the mark column is updated.
- `:OLD.mark` represents the previous mark.
- `:NEW.mark` represents the updated mark.
- The trigger compares the old and new marks.
- If the new mark is lower than the old mark, the update is rejected.

**Testing the Trigger**

```
UPDATE student
SET mark = 98
WHERE id = 101;
```

```
UPDATE student
SET mark = 50
WHERE id = 101;
```

**Expected Result:** The second UPDATE statement displays `Mark cannot be reduced`.

### **Example: AFTER UPDATE Trigger**

**Objective:** Display the previous and updated marks.

```
CREATE OR REPLACE TRIGGER student_update_msg
AFTER UPDATE OF mark
ON student
FOR EACH ROW
BEGIN
    DBMS_OUTPUT.PUT_LINE('Previous Mark: ' || :OLD.mark);
    DBMS_OUTPUT.PUT_LINE('Updated Mark: ' || :NEW.mark);
END;
/
```

**Explanation:**

- The trigger executes after the mark is successfully updated.
- `:OLD.mark` displays the previous mark.
- `:NEW.mark` displays the updated mark.

**Testing**

```
UPDATE student
SET mark = 99
WHERE id = 101;
```

## **5. Implementing DELETE Triggers**

A DELETE trigger executes automatically whenever a record is deleted from a table.

### **Example: BEFORE DELETE Trigger**

**Objective:** Prevent deletion of a student record.

```
CREATE OR REPLACE TRIGGER prevent_student_delete
BEFORE DELETE
ON student
FOR EACH ROW
BEGIN
    RAISE_APPLICATION_ERROR(-20003, 'Student records cannot be deleted');
END;
/
```

**Explanation:**

- The trigger executes before deleting a student record.
- `RAISE_APPLICATION_ERROR` stops the DELETE operation.
- The student record remains unchanged.

**Testing**

```
DELETE FROM student
WHERE id = 101;
```

**Expected Result:** The deletion is rejected with the message `Student records cannot be deleted`.

### **Example: AFTER DELETE Trigger**

**Objective:** Display the deleted student's details.

```
CREATE OR REPLACE TRIGGER student_delete_msg
AFTER DELETE
ON student
FOR EACH ROW
BEGIN
    DBMS_OUTPUT.PUT_LINE('Deleted Student ID: ' || :OLD.id);
    DBMS_OUTPUT.PUT_LINE('Deleted Student Name: ' || :OLD.name);
END;
/
```

**Explanation:**

- The trigger executes after a successful DELETE operation.
- `:OLD.id` retrieves the deleted student's ID.
- `:OLD.name` retrieves the deleted student's name.
- `:OLD` is used because the record is no longer available in the table.

**Testing**

```
DELETE FROM student
WHERE id = 104;
```

## **6. Practical Example: Audit Table Using Triggers**

An audit table stores information about database operations. It helps administrators track changes made to important records.

### **Step 1: Create Audit Table**

```
CREATE TABLE student_audit (
    audit_id NUMBER,
    student_id NUMBER,
    operation VARCHAR2(20),
    old_mark NUMBER,
    new_mark NUMBER,
    operation_date DATE
);
```

### **Step 2: Create Audit Sequence**

```
CREATE SEQUENCE student_audit_seq
START WITH 1
INCREMENT BY 1;
```

### **Step 3: Create AFTER UPDATE Trigger**

```
CREATE OR REPLACE TRIGGER student_update_audit
AFTER UPDATE OF mark
ON student
FOR EACH ROW
BEGIN
    INSERT INTO student_audit
    VALUES (
        student_audit_seq.NEXTVAL,
        :OLD.id,
        'UPDATE',
        :OLD.mark,
        :NEW.mark,
        SYSDATE
    );
END;
/
```

**Explanation:**

- The audit trigger executes after a student's mark is updated.
- `student_audit_seq.NEXTVAL` generates a unique audit ID.
- `:OLD.id` stores the student ID.
- `:OLD.mark` stores the previous mark.
- `:NEW.mark` stores the updated mark.
- `SYSDATE` records the date and time of the operation.
- The audit details are inserted automatically into `student_audit`.

### **Step 4: Test the Audit Trigger**

```
UPDATE student
SET mark = 95
WHERE id = 102;
```

### **Step 5: View Audit Records**

```
SELECT * FROM student_audit;
```

**Expected Result:** The audit table displays the student ID, operation type, previous mark, updated mark, and operation date.

## **7. Managing Packages and Triggers**

### **View All Packages**

```
SELECT OBJECT_NAME, STATUS
FROM USER_OBJECTS
WHERE OBJECT_TYPE IN ('PACKAGE', 'PACKAGE BODY');
```

### **View All Triggers**

```
SELECT TRIGGER_NAME, TABLE_NAME, STATUS
FROM USER_TRIGGERS;
```

### **View Trigger Source Code**

```
SELECT TRIGGER_NAME, TRIGGER_BODY
FROM USER_TRIGGERS;
```

### **Disable a Trigger**

```
ALTER TRIGGER check_student_mark DISABLE;
```

### **Enable a Trigger**

```
ALTER TRIGGER check_student_mark ENABLE;
```

### **Drop a Trigger**

```
DROP TRIGGER check_student_mark;
```

### **Drop a Package**

```
DROP PACKAGE student_pkg;
```

## **8. Practical Exercises**

**Exercise 1: Student Management Package**

Create a package named `student_pkg` containing the following procedures and functions:

1. `add_student` – Insert a new student record.
2. `update_student` – Update student details.
3. `delete_student` – Delete a student record.
4. `get_student_mark` – Return the mark of a particular student.

**Exercise 2: INSERT Triggers**

1. Create a BEFORE INSERT trigger to prevent negative marks.
2. Create an AFTER INSERT trigger to display a message after inserting a student.

**Exercise 3: UPDATE Triggers**

1. Create a BEFORE UPDATE trigger to prevent marks greater than 100.
2. Create an AFTER UPDATE trigger to display the old and new marks.

**Exercise 4: DELETE Triggers**

1. Create a BEFORE DELETE trigger to prevent deletion of student records with marks greater than 90.
2. Create an AFTER DELETE trigger to display the deleted student's details.

**Exercise 5: Audit Trigger**

Create an audit table and an AFTER UPDATE trigger to record the previous mark, updated mark, student ID, and operation date.

## **9. Important Differences**

### **Package vs Trigger**

| Package                                             | Trigger                                                      |
| --------------------------------------------------- | ------------------------------------------------------------ |
| Groups related procedures and functions.            | Executes automatically when a database event occurs.         |
| Executed explicitly by the user or another program. | Executed automatically by Oracle.                            |
| Contains a specification and body.                  | Contains a trigger definition and PL/SQL block.              |
| Used for code reusability and modular programming.  | Used for automatic validation, auditing, and business rules. |
| Can contain multiple procedures and functions.      | Associated with specified database events.                   |

### **BEFORE Trigger vs AFTER Trigger**

| BEFORE Trigger                                    | AFTER Trigger                                      |
| ------------------------------------------------- | -------------------------------------------------- |
| Executes before the database operation.           | Executes after the database operation.             |
| Commonly used for validation.                     | Commonly used for auditing and logging.            |
| Can modify `:NEW` values during INSERT or UPDATE. | Cannot modify `:NEW` values.                       |
| Can prevent an invalid operation.                 | Can perform additional operations after the event. |

## **10. Learning Outcomes**

After completing this practical session, students will be able to:

1. Understand the purpose and structure of PL/SQL packages.
2. Create package specifications and package bodies.
3. Execute procedures and functions through packages.
4. Understand different types of database triggers.
5. Implement BEFORE and AFTER triggers for INSERT, UPDATE, and DELETE operations.
6. Use `:OLD` and `:NEW` variables inside triggers.
7. Validate records using trigger conditions.
8. Maintain audit information using database triggers.
9. Manage, enable, disable, and drop packages and triggers.

**Conclusion:** PL/SQL Packages improve code organization and reusability, while Database Triggers automate database operations and help maintain data consistency, security, and business rules.
