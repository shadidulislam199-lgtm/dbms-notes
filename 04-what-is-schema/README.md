# What Is Schema?

[Back to main page](../README.md)

A schema is the **logical representation** of a database. It shows how the data is organized: which tables exist, which columns they have, and how they are related. It does not contain the data itself.

**Real-life example:** A schema is like the plan of a house. The plan shows the rooms, but nobody lives in the plan.

## Schema in RDBMS

RDBMS means Relational Database Management System. In an RDBMS, data is stored in tables, so the schema is the design of those tables.

### Student

| Roll No | Name | Address |
|---|---|---|

### Course

| Cid | Name | Duration |
|---|---|---|

The same schema can be written in short form:

```text
Student (Roll_No, Name, Address)
Course (Cid, Name, Duration)
```

## Creating a Schema with SQL

The part of SQL used to create the schema is **DDL (Data Definition Language)**.

```sql
CREATE TABLE Student (
    Roll_No INT PRIMARY KEY,
    Name    VARCHAR(50),
    Address VARCHAR(100)
);

CREATE TABLE Course (
    Cid      INT PRIMARY KEY,
    Name     VARCHAR(50),
    Duration VARCHAR(20)
);
```

Main DDL commands:

| Command | Job |
|---|---|
| `CREATE` | Makes a new table |
| `ALTER` | Changes the design of a table |
| `DROP` | Deletes a table completely |
| `TRUNCATE` | Removes all rows but keeps the table |

## Schema vs Instance

The data stored in the database at one moment is called an **instance**.

| Point | Schema | Instance |
|---|---|---|
| Meaning | Design of the database | Data in the database at one moment |
| Changes | Rarely | Often |
| Example | `Student (Roll_No, Name, Address)` | `101, Rahim, Dhaka` |

## Handwritten Note

![Handwritten note on what is schema](07-what-is-schema.jpg)
