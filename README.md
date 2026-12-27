# 🎓 Student Management System

A beginner-friendly **Java Student Management System** demonstrating **CRUD operations** using **Hibernate ORM** with **Annotations** and **PostgreSQL**.

---

## 🧠 Concepts Covered

- CRUD (Create, Read, Update, Delete) operations
- Hibernate ORM with Annotations
- PostgreSQL database connectivity
- Session and transaction handling

---

## ✨ Features

- ➕ Add a new student
- ✏️ Update existing student details
- 🗑️ Delete a student by roll number
- 📋 View all students

Each student record includes:

- Roll Number
- Name
- Age
- Address

---

## 🔧 Skills Practiced

- Hibernate configuration using `hibernate.cfg.xml`
- Hibernate session management
- Entity mapping with annotations
- Transaction handling

---

## 🛠️ Technologies Used

- Java 8+
- Hibernate 5+
- PostgreSQL
- JDBC Driver
- IDE: IntelliJ IDEA / Eclipse

---

## 📁 Project Structure

```
StudentManagementSystem/
│
├── src/main/java/com/learning
│   ├── Student.java      # Entity class
│   └── Main.java         # Main application with CRUD operations
├── src/main/resources
│   └── hibernate.cfg.xml # Hibernate configuration
└── README.md             # Project documentation
```

---

## 🚀 Getting Started

### Prerequisites

- Java installed
- PostgreSQL running
- Hibernate libraries in classpath
- PostgreSQL JDBC driver

### Setup Steps

1. Clone the repository:
   ```bash
   git clone https://github.com/mhnuk2007/StudentManagementSystem.git
   cd StudentManagementSystem
   ```

2. Create the PostgreSQL database:
   ```sql
   CREATE DATABASE studentdb;
   ```

3. Configure your `hibernate.cfg.xml` file:
   ```xml
   <property name="hibernate.connection.driver_class">org.postgresql.Driver</property>
   <property name="hibernate.connection.url">jdbc:postgresql://localhost:5432/studentdb</property>
   <property name="hibernate.connection.username">postgres</property>
   <property name="hibernate.connection.password">YOUR_DATABASE_PASSWORD</property>
   ```

4. Compile and run `Main.java` in your IDE.

---

## 📷 Sample Output

```text
My first hibernate project
Student{rollNo=109, sName='Kajal', sAge=25}
Student{rollNo=109, sName='Kajal', sAge=25}
Updated successfully
Student{rollNo=110, sName='Malathi', sAge=23}
Student{rollNo=109, sName='Kajal', sAge=25}
Student{rollNo=110, sName='Malathi', sAge=23}
Deleted successfully
```

---

## 📜 License

This project is licensed under the MIT License.

---

## 📫 Contact

Developed by **Mohan Lal**

---

**Mohan Lal** · [Portfolio](https://mhnuk2007.tech/) · [LinkedIn](https://www.linkedin.com/in/mhnuk2007/) · [GitHub Profile](https://github.com/mhnuk2007)
