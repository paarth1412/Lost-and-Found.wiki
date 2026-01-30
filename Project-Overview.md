# Project Overview

## Lost and Found Management System

The **Lost and Found Management System** is a database-driven application designed to help users report, search, and recover lost items using a centralized system. The project focuses on proper database design, data integrity, and structured interaction between users and stored information, as required in a DBMS course.

---

## Objective

The primary objective of this project is to:
- Design and implement a relational database for a real-world problem
- Apply DBMS concepts such as entities, relationships, keys, and constraints
- Provide a simple workflow for reporting and managing lost and found items

---

## System Description

The system allows users to:
- Report items as **lost** or **found**
- Store item details such as description, category, location, and date
- Search for reported items
- Claim items after verification

An administrator manages and verifies reports to ensure correctness and avoid misuse.

---

## User Roles

- **User**
  - Register and log in
  - Report lost or found items
  - Search items in the system
  - Request to claim an item

- **Administrator**
  - View all reports
  - Verify claims
  - Update item status (lost / found / claimed)

---

## Database Design Focus

The database is designed using core DBMS principles:
- Proper entity identification (User, Item, Reports)
- Use of primary and foreign keys
- Referential integrity using constraints
- Normalized schema to reduce redundancy

The complete ER diagram and relational schema are documented in separate wiki sections.

---

## Technologies Used

- **Database:** MariaDB (MySQL compatible)
- **Backend Environment:** Node.js
- **Development Platform:** Ubuntu (via WSL)
- **Version Control & Documentation:** Git and GitHub Wiki

---

## Scope of the Project

This project is developed as part of the **DBMS laboratory coursework** and focuses on:
- Database setup and configuration
- Schema design and relationships
- SQL-based data management
- Basic backend interaction with the database

Advanced features such as payment systems, machine learning, or large-scale deployment are outside the scope of this project.

---

## Conclusion

The Lost and Found Management System demonstrates the practical application of DBMS concepts through a structured and real-world use case. The project emphasizes correct database design, clarity, and reproducibility.
