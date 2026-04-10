# 📊 Grade Book Database System

A relational database system designed to manage courses, students, assignments, and grades efficiently. This project demonstrates core database concepts including schema design, relationships, constraints, and advanced SQL queries.

---

## 🚀 Project Overview

The Grade Book Database provides a structured way to store and analyze academic data. It allows instructors to manage course information, track student performance, and calculate final grades automatically.

---

## 🧱 Database Schema

The system consists of the following tables:

- **Course** – Stores course details (department, semester, year)
- **Student** – Stores student information
- **GradingCategory** – Defines categories (Homework, Tests, etc.) with weights
- **Assignment** – Linked to categories with max points
- **Enrollment** – Connects students to courses
- **AssignmentGrade** – Stores student scores per assignment

---

## 🔗 Key Relationships

- A **Course** has many **Grading Categories**
- A **Grading Category** has many **Assignments**
- A **Student** can enroll in many **Courses**
- A **Student** receives grades for **Assignments**

---

## ⚙️ Features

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

## 🧪 Example Functionality

- View all students in a course  
- Calculate average, highest, and lowest scores  
- Generate full performance reports  
- Compute final grades using category weights  
- Apply grade curves with constraints  
- Drop lowest assignment per category  

---

## 📈 Final Grade Calculation

Final grades are calculated using weighted categories:

Supports:
- Missing data handling (`COALESCE`)  
- Safe division (`NULLIF`)  
- Window functions for advanced grading logic  

---

## 🧠 Challenges

- Designing correct relationships (PK/FK)  
- Ensuring data integrity (constraints)  
- Handling weighted grading correctly  
- Writing complex SQL queries:
  - Joins  
  - Aggregations  
  - Window functions  

---

## 🔮 Future Improvements

- Web-based user interface  
- Student/instructor login system  
- Real-time dashboards  
- Data visualization (charts)  
- Integration with learning platforms  

---

## 🛠️ Technologies Used

- MySQL 8+  
- SQL (DDL, DML, Advanced Queries)  

---

## 📂 How to Run

1. Open MySQL Workbench (or any SQL environment)  
2. Run the script:
   GradeBookDatabase.sql  
3. Execute queries to view results and reports  

---

## 🎥 Demo

The project includes a live demo showing:
- Data insertion  
- Query execution  
- Grade calculations  
- Performance reports  

---

## 📌 Author

Shaniah Smith and Carlie Bosier  
Howard University – Computer Science  

---

## ⭐ Acknowledgments

This project was developed as part of a Database Systems course to demonstrate real-world database design and SQL skills.
