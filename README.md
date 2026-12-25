# Database Management System (DBMS)

A topic outline of my DBMS study notes.

Topics marked with `*` are important. Topics marked with `**` are very important.

## Contents

1. [Basic Introduction](#1-basic-introduction)
2. [ER Model](#2-er-model)
3. [Basics of Keys](#3-basics-of-keys)
4. [Normalization](#4-normalization)
5. [Transaction Control and Concurrency](#5-transaction-control-and-concurrency)
6. [SQL and Relational Algebra](#6-sql-and-relational-algebra)
7. [Indexing](#7-indexing)

## 1. Basic Introduction

[Read full notes](topics/01-basic-introduction.md)

- 2-tier architecture
- 3-tier architecture
- 3-schema architecture `*`
  - Data independence
- 3 levels of abstraction `*`
- Data models
  - Network
  - Hierarchical
  - Relational `*`
  - ER `*`
  - Object-oriented

## 2. ER Model

- Attributes
- Types of relationship

## 3. Basics of Keys

- Primary key
- Candidate key
- Super key
- Alternate key
- Foreign key

## 4. Normalization

- Closure method
- Functional dependency
- 1NF
- 2NF
- 3NF
- BCNF

## 5. Transaction Control and Concurrency

### Transaction

- ACID properties
- Conflicts
  - Read-Write (R-W)
  - Write-Read (W-R)
  - Write-Write (W-W)
- Conflict serializability `**`
- Recoverability

### Concurrency Control

- Two-phase locking (2PL)
- Timestamp

## 6. SQL and Relational Algebra

- DDL, DML, DCL
- Constraints
- Aggregate functions
- Joins
- Nested queries `**`
  - `IN`
  - `NOT IN`
  - `ANY`
  - `ALL`

## 7. Indexing

- Primary index
- Secondary index
- Clustered index
- Multi-level index
  - B-tree
  - B+ tree

## Handwritten Notes

![DBMS overview](images/01-dbms-overview.jpg)

![DBMS topics part 1](images/02-dbms-topics-part-1.jpg)

![DBMS topics part 2](images/03-dbms-topics-part-2.jpg)

## Author

Md. Sajidul Islam
