# Grade Book Database Project

## Authors

Carlie Bosier, Shaniah Smith

---

## Project Overview

The Grade Book Database provides a structured way to store and analyze academic data. It allows instructors to manage course information, track student performance, and calculate final grades automatically.

---

## How to Run

1. Open MySQL Workbench (or any MySQL client).
2. Open the file `GradeBookDatabase.sql`.
3. Execute the entire script.

**How to Run in Terminal**

/usr/local/mysql/bin/mysql -u root -p < "GradeBookDatabase.sql"

**The script will:**

* Drop and recreate the database
* Create all tables
* Insert sample data
* Run all required queries (Tasks 3–12)

---

## Database Schema

The system consists of the following tables:

- **Course** – Stores course details (department, semester, year)
- **Student** – Stores student information
- **GradingCategory** – Defines categories (Homework, Tests, etc.) with weights
- **Assignment** – Linked to categories with max points
- **Enrollment** – Connects students to courses
- **AssignmentGrade** – Stores student scores per assignment

---

## Key Relationships

- A **Course** has many **Grading Categories**
- A **Grading Category** has many **Assignments**
- A **Student** can enroll in many **Courses**
- A **Student** receives grades for **Assignments**

---

## Features

- Structured relational database design  
- Enforced data integrity using:
  - Primary Keys  
  - Foreign Keys  
  - Constraints  
- Weighted grading system  
- Grade calculations with SQL  
- Performance reporting  
- Grade adjustments (curves)  
- Dropping lowest grades (advanced query)  

---

## Final Grade Calculation

Final grades are calculated using weighted categories:

Supports:
- Missing data handling (`COALESCE`)  
- Safe division (`NULLIF`)  
- Window functions for advanced grading logic  

---

## Technologies Used

- MySQL 8+  
- SQL (DDL, DML, Advanced Queries)  

---

## Demo

The project includes a live demo showing:
- Data insertion  
- Query execution  
- Grade calculations  
- Performance reports  

---


