# Student Management System

## 📌 Project Overview

The **Student Management System** is a Java-based web application developed using Spring Boot and MySQL. It helps manage student records efficiently by performing CRUD (Create, Read, Update, Delete) operations.

The application allows users to add new students, view all student records, update existing student information, search for individual students, and delete student records.

## 🚀 Features

- Add/Register new students.
- View all student records.
- Search student details by ID.
- Update existing student information.
- Delete student records.
- Store and manage student data using MySQL.
- Perform database operations using Spring Data JPA.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Java | Backend programming |
| Spring Boot | Application development |
| Spring Data JPA | Database operations |
| Hibernate | ORM framework |
| MySQL | Database |
| Maven | Dependency management |
| Eclipse IDE | Development environment |
| Postman | API testing |

## 📂 Project Structure

```text
StudentManagementSystem/
│
├── src/main/java/
│   └── com/StudentManagementSystem/
│       ├── controller/
│       ├── entity/
│       ├── repository/
│       ├── service/
│       └── StudentManagementSystemApplication.java
│
├── src/main/resources/
│   ├── application.properties
│   └── templates/
│
├── src/test/
│
├── pom.xml
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/StudentManagementSystem.git
```

### 2. Open the Project

Import the project into Eclipse IDE or IntelliJ IDEA as an existing Maven project.

### 3. Configure MySQL Database

Create a database in MySQL:

```sql
CREATE DATABASE sms;
```

Configure your `application.properties` file:

```properties
spring.application.name=StudentManagementSystem

spring.datasource.url=jdbc:mysql://localhost:3306/sms
spring.datasource.username=root
spring.datasource.password=YOUR_PASSWORD

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

Replace `YOUR_PASSWORD` with your MySQL password.

### 4. Run the Application

Run the main Spring Boot application class.

The application will start at:

```text
http://localhost:8080
```

## 🔄 CRUD Operations

| Operation | Description |
|---|---|
| Create | Register a new student |
| Read | Display all student records |
| Search | Find a student by ID |
| Update | Modify student information |
| Delete | Remove a student record |

## 🧪 Testing

The application can be tested using Postman to verify the CRUD operations and check whether student records are successfully stored, retrieved, updated, and deleted.

## 🎯 Learning Outcomes

- Understanding Java backend development.
- Learning Spring Boot application architecture.
- Implementing CRUD operations.
- Connecting Java applications with MySQL.
- Understanding Spring Data JPA and Hibernate.
- Working with the MVC architecture.

## 👨‍💻 Author

**Your Name**

Java Developer | Spring Boot | MySQL

GitHub: https://github.com/YOUR-USERNAME

---

⭐ If you find this project useful, feel free to star the repository!# Student-management-system
