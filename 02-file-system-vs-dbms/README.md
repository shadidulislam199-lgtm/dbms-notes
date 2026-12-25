# File System vs DBMS

[Back to main page](../README.md)

Many users connect to one server to get data. A file system and a DBMS handle this in different ways.

## Comparison

`**` means very important.

| No. | Point | File System | DBMS |
|---|---|---|---|
| 1 | Data access | To get 1 KB of data from a 25 GB file, the whole file may have to be sent. | A query returns only the 1 KB that is needed. |
| 2 | Attributes | The user must know file details, such as name and location. | The user does not need to know where the data is stored. |
| 3 | Concurrency | Many users changing the same file can cause wrong data. | Concurrency control keeps the data correct. |
| 4 | Security `**` | Basic access control on the whole file. | Role-based access control. Each role sees only what it is allowed to see. |
| 5 | Redundancy | The same data is often repeated in many files. | Repeated data is reduced using keys and normalization. |

## Concurrency cases

This happens when two users work on the same data at the same time.

| Case | Meaning | Problem? |
|---|---|---|
| RR | Read - Read | No |
| RW | Read - Write | Possible |
| WR | Write - Read | Possible |
| WW | Write - Write | Possible |

## Role-based access control

Example of a university database:

| Role | Can do |
|---|---|
| Student | View own marks |
| Faculty | Enter marks for own courses |
| Dean | View reports of all departments |

## Handwritten Note

![Handwritten note on file system vs DBMS](05-file-system-vs-dbms.jpg)
