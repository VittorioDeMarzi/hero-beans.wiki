[Resource](https://aws.amazon.com/compare/the-difference-between-mysql-vs-postgresql/#:~:text=Summary%20of%20differences%3A%20PostgreSQL%20vs%20MySQL,-Category&text=MySQL%20has%20limited%20support%20of,stored%20procedures%20in%20multiple%20languages.)

## Both MySQL & PostgreSQL
- **relational database management** system where you can store tables with columns and rows
- use **SQL**
- **open source**
- built-in data backup, **replication**, access control
- suitable for most cases

## MySQL
- offers **ACID** compliance only when you use it with **InnoDB** and **NDB Cluster** storage engines or software modules.
- **concurrency control (MVCC)** depends on the engine
   - MVCC is fully supported when you use the InnoDB storage engine
- B-Tree indexing
- MySQL is a **purely relational database** -> does not understand objects
- shorter learning curve, simple to set up
- faster read operations -> single process for multiple users
- slower write operation with usage of locks
- supports enum type, but it gets mapped to varchar or int

## PostgreSQL
- **object-relational** database
- has more features than MySQL
- more flexibility with datatypes, scalability, concurrency and data integrity
- fully **ACID**-compliant
- PostgreSQL supports **MVCC** in all configurations
- more index types
- in PostgreSQL, **you can store data as objects with properties**
- supports other additional data types like arrays and XML
- you can precompute some values in advance (like the total value of all orders over a given period) to create materialized views; materialized views improve database performance for complicated queries
- PostgreSQL supports the INSTEAD OF trigger, so you can run complex SQL statements using functions
- better suited for frequent write operations and complex queries
  - has built-in concurrency control that does not require read-write locks
- supports custom enumerated data type

## What did we chose?

## Amazon RDS
- tasks: managing time-consuming database administration tasks, including backups, upgrades, software patching, performance improvements, monitoring, scaling, and replication


