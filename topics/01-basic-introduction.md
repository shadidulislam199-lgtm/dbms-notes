# Basic Introduction

[Back to contents](../README.md)

## Database System

A database system has two parts: the **database** and the **DBMS**.

```mermaid
flowchart TD
    A["Database System"] --> B["Database"]
    A --> C["DBMS"]
    B --> D["Structured (RDBMS)"]
    B --> E["Unstructured"]
    D --> F["IRCTC"]
    D --> G["University"]
    E --> H["Web pages"]
    C --> I["SQL Server"]
    C --> J["Oracle"]
    C --> K["MySQL"]
    C --> L["DB2"]
```

## Database

A database is a collection of related data.

| Type | Meaning | Example |
|---|---|---|
| Structured | Data stored in a fixed format, such as tables. Managed by an RDBMS. | IRCTC (railway ticket booking), university records |
| Unstructured | Data with no fixed table format. | Web pages |

## DBMS

A DBMS (Database Management System) is software used to perform operations on a database.

Main operations:

- Insert data
- Update data
- Delete data
- Retrieve data

Examples:

- SQL Server
- Oracle (9i, 11g, 12c)
- MySQL
- DB2

## Table

An RDBMS stores data in tables. Each column is an attribute. Each row is one record.

| Student_ID | Name | Department |
|---|---|---|
| 101 | Rahim | CSE |
| 102 | Karim | EEE |

In this table, `Student_ID`, `Name` and `Department` are the columns.

## Handwritten Note

![Handwritten note on database system](../images/04-database-system.jpg)
