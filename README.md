<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=250&color=0:141E30,50:243B55,100:00C9A7&text=STUDENT%20MANAGEMENT%20SYSTEM&fontSize=40&fontColor=ffffff&fontAlignY=38&desc=JAVA%20%7C%20SPRING%20BOOT%20%7C%20MYSQL&descAlignY=58&descSize=19" width="100%" />

<b>A Secure & Role-Based Student Management REST API</b>

<br/><br/>

<img src="https://img.shields.io/badge/Java-17%2B-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" />
<img src="https://img.shields.io/badge/Spring%20Boot-4.2.0-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" />
<img src="https://img.shields.io/badge/Spring%20Security-7.2-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white" />
<img src="https://img.shields.io/badge/MySQL-8.0-4479A1?style=for-the-badge&logo=mysql&logoColor=white" />

</div>

## 📌 About

A REST API to manage student records. Spring Security protects the endpoints, and access depends on the user's role.

## ✨ Features

- Add, view, update and delete students
- Role-based access control (ADMIN and CUSTOMER)
- Customers can add records and update their own information
- Data stored in MySQL

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Language | Java 17+ |
| Framework | Spring Boot 4.2.0 |
| Security | Spring Security 7.2 |
| Database | MySQL 8.0 |
| Build Tool | Maven |

## 🔗 API Endpoints

| Method | Endpoint | Description | Access |
|---|---|---|---|
| GET | `/api/students` | Get all students | ADMIN, CUSTOMER |
| GET | `/api/students/{id}` | Get a student by ID | ADMIN, CUSTOMER |
| POST | `/api/students` | Add a student | ADMIN, CUSTOMER |
| PUT | `/api/students/{id}` | Update a student | ADMIN, CUSTOMER (own info only) |
| DELETE | `/api/students/{id}` | Delete a student | ADMIN |

## 🚀 Getting Started

### Prerequisites

- JDK 17 or above
- MySQL 8.0
- Maven

### 1. Clone the repository

```bash
git clone https://github.com/Jaisingh231/student-management-system.git
cd student-management-system
```

### 2. Create the database

```sql
CREATE DATABASE student_db;
```

### 3. Configure `application.properties`

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/student_db
spring.datasource.username=your_username
spring.datasource.password=your_password
spring.jpa.hibernate.ddl-auto=update
```

### 4. Run the application

```bash
mvn spring-boot:run
```

The application runs on `http://localhost:8080`.

## 👨‍💻 Author

**Jai Singh Thakur**

[GitHub](https://github.com/Jaisingh231) · [LinkedIn](https://www.linkedin.com/in/jai-singh-thakur-549854194)
