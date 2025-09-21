# E-commerce Store Database

## Project Context

This project implements a **Database Management System (DBMS)** for an **E-commerce Store** using **MySQL**.  
It was designed as part of a database assignment to demonstrate schema design, relationships, and constraints.

## Objectives

- Design a relational schema for a real-world use case (**E-commerce**).  
- Include tables for **Users, Products, Orders, Payments, Inventory, Reviews, Wishlists, and Activity Logs**.  
- Enforce data integrity with **PRIMARY KEY, FOREIGN KEY, NOT NULL, UNIQUE, CHECK** constraints.  
- Model relationships:
  - **One-to-One** → Users ↔ User Profiles  
  - **One-to-Many** → Users ↔ Orders, Users ↔ Addresses  
  - **Many-to-Many** → Products ↔ Categories, Orders ↔ Products (via Order Items)  

## Deliverables

The provided SQL script (`ecommerce_database_schema.sql`) includes:

- `CREATE DATABASE` statement  
- `CREATE TABLE` statements for all entities  
- Relationship constraints (`FOREIGN KEY` references)  
- Example view (`vw_order_summary`) for reporting  

## Usage

1. Open MySQL and run the script:  
   ```sql
   SOURCE ecommerce_database_schema.sql;
   ```

2. Verify tables with:  
   ```sql
   SHOW TABLES;
   ```

3. Extend the schema with test data using `INSERT` statements.  

---

**Note:** This README explains the **context** of the project. Technical implementation is contained in the `.sql` file.
