&#x20;\<div align="center">

\<img src="[https://capsule-render.vercel.app/api?type=venom&height=220&color=0:141E30,50:243B55,100:00C9A7&text=STUDENT%20MANAGEMENT%20SYSTEM&fontSize=34&fontColor=ffffff&fontAlignY=45&desc=Secure%20%7C%20Scalable%20%7C%20Role-Based%20REST%20API&descAlignY=65&descSize=16](https://capsule-render.vercel.app/api?type=venom\&height=220\&color=0:141E30,50:243B55,100:00C9A7\&text=STUDENT%20MANAGEMENT%20SYSTEM\&fontSize=34\&fontColor=ffffff\&fontAlignY=45\&desc=Secure%20%7C%20Scalable%20%7C%20Role-Based%20REST%20API\&descAlignY=65\&descSize=16)" width="100%" />

\<br/>

\<a href="[https://www.java.com/](https://www.java.com/)">\<img src="[https://img.shields.io/badge/Java-17%2B-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white](https://img.shields.io/badge/Java-17%2B-ED8B00?style=for-the-badge\&logo=openjdk\&logoColor=white)" />\</a>
\<a href="[https://spring.io/projects/spring-boot](https://spring.io/projects/spring-boot)">\<img src="[https://img.shields.io/badge/Spring%20Boot-4.2.0-6DB33F?style=for-the-badge&logo=springboot&logoColor=white](https://img.shields.io/badge/Spring%20Boot-4.2.0-6DB33F?style=for-the-badge\&logo=springboot\&logoColor=white)" />\</a>
\<a href="[https://spring.io/projects/spring-security](https://spring.io/projects/spring-security)">\<img src="[https://img.shields.io/badge/Spring%20Security-7.2-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white](https://img.shields.io/badge/Spring%20Security-7.2-6DB33F?style=for-the-badge\&logo=springsecurity\&logoColor=white)" />\</a>
\<a href="[https://www.mysql.com/](https://www.mysql.com/)">\<img src="[https://img.shields.io/badge/MySQL-8.0-4479A1?style=for-the-badge&logo=mysql&logoColor=white](https://img.shields.io/badge/MySQL-8.0-4479A1?style=for-the-badge\&logo=mysql\&logoColor=white)" />\</a>

\<br/>\<br/>

**A modern backend application for managing student records with secure authentication and role-based access control.**

\<br/>

[ Features ](#-key-features) • [ Architecture ](#-application-architecture) • [ APIs ](#-api-endpoints) • [ Installation ](#-getting-started)

\</div>

---

## ✨ About The Project

\<table>
\<tr>
\<td>

**Student Management System** is a feature-rich REST API developed using Java and Spring Boot.

Designed with a layered architecture, it provides secure user authentication, role-based authorization, student ownership validation, dynamic search, pagination, sorting, and advanced filtering.

The project focuses on practical backend development concepts, clean code organization, database relationships, and secure API design.

\</td>
\</tr>
\</table>

## 🚀 Key Features

\<table>
\<tr>
\<td width="50%">

### 🔐 Security

- Database-backed authentication
- Spring Security integration
- BCrypt password hashing
- Role-based authorization
- Student ownership validation

\</td>
\<td width="50%">

### 📚 Student Management

- Create student records
- Retrieve student details
- Update student information
- Delete student records
- User-student relationship

\</td>
\</tr>
\<tr>
\<td width="50%">

### 🔎 Search & Filtering

- Search by student name
- Search by department
- Dynamic multi-criteria filtering
- Salary range filtering
- Spring Data JPA Specifications

\</td>
\<td width="50%">

### ⚙️ API Capabilities

- Pagination
- Dynamic sorting
- DTO-based responses
- Request validation
- Global exception handling
- Swagger / OpenAPI documentation

\</td>
\</tr>
\</table>

## 🛠️ Tech Stack

\<div align="center">

|                                                       Backend                                                      |                                                Database                                                |                                                                  Tools                                                                 |
| :----------------------------------------------------------------------------------------------------------------: | :----------------------------------------------------------------------------------------------------: | :------------------------------------------------------------------------------------------------------------------------------------: |
| \<img src="[https://skillicons.dev/icons?i=java,spring](https://skillicons.dev/icons?i=java,spring)" height="65"/> | \<img src="[https://skillicons.dev/icons?i=mysql](https://skillicons.dev/icons?i=mysql)" height="65"/> | \<img src="[https://skillicons.dev/icons?i=idea,maven,git,github](https://skillicons.dev/icons?i=idea,maven,git,github)" height="65"/> |
|                                        Java · Spring Boot · Spring Security                                        |                                         MySQL · Hibernate · JPA                                        |                                                     IntelliJ · Maven · Git · GitHub                                                    |

\<br/>

\<img src="[https://skillicons.dev/icons?i=postman](https://skillicons.dev/icons?i=postman)" height="38" />

**API Testing:** Postman · Swagger UI

\</div>

## 🏗️ Application Architecture

\<div align="center">

```mermaid
flowchart TD
    A["🌐 Client / Swagger UI"] --> B["Student Controller"]
    B --> C["Student Service"]
    C --> D["Student Repository"]
    C --> E["AppUser Repository"]
    D --> F[("MySQL Database")]
    E --> F
    G["Spring Security"] -.-> B
    H["DTO & Validation"] -.-> B
    I["Global Exception Handler"] -.-> B
```

\</div>

### 📂 Project Structure

```text
src/main/java/org/springprac/com/
│
├── config/             # OpenAPI configuration
├── controller/         # REST API endpoints
├── dto/                # Request and response DTOs
├── Entity/             # JPA entities
├── exception/          # Custom exceptions and handlers
├── repository/         # Spring Data repositories
├── securityconfig/     # Spring Security configuration
├── service/            # Business logic
├── specification/     # Dynamic search specifications
│
└── SpringpracApplication.java
```

## 🔐 Role-Based Access Control

\<div align="center">

|         Role         | Permissions                                                |
| :------------------: | ---------------------------------------------------------- |
|    👤 **CUSTOMER**   | Create records and access, update, or delete owned records |
|     🛡️ **ADMIN**    | Access and manage all student records                      |
| 👑 **PRODUCT_OWNER** | Access and manage all student records                      |

\</div>

**Authentication Flow**

1. User submits credentials through HTTP Basic Authentication.
2. Spring Security authenticates through the custom UserDetailsService.
3. User credentials are retrieved from MySQL.
4. BCrypt validates the password.
5. Role-based authorization controls API access.

> Note: The current `/all` endpoint allows customers to retrieve the complete student list. Individual record operations enforce ownership checks.

## 🌐 API Endpoints

**Base URL:** `http://localhost:8080/api/request`

|   Method  | Endpoint             | Function             |
| :-------: | -------------------- | -------------------- |
|  🟢 POST  | `/request`           | Create student       |
|   🔵 GET  | `/all`               | Get all students     |
|   🔵 GET  | `/{id}`              | Get student by ID    |
|   🔵 GET  | `/page`              | Pagination & sorting |
|   🟠 PUT  | `/{id}`              | Update student       |
| 🔴 DELETE | `/{id}`              | Delete student       |
|   🔵 GET  | `/search/name`       | Search by name       |
|   🔵 GET  | `/search/department` | Search by department |
|   🔵 GET  | `/filter`            | Advanced filtering   |

### Example: Create Student

**Request**

```http
POST /api/request/request
Content-Type: application/json
```

```json
{
  "name": "Rahul",
  "department": "Computer Science",
  "salary": 45000
}
```

### Example: Advanced Filtering

```http
GET /api/request/filter?name=Rahul&department=Computer&minSalary=30000&maxSalary=60000
```

### Example: Pagination & Sorting

```http
GET /api/request/page?page=0&size=5&sortBy=salary&direction=desc
```

## 🗄️ Database Relationship

\<div align="center">

```mermaid
erDiagram
    APP_USERS ||--o{ STUDENT : owns

    APP_USERS {
        bigint id PK
        varchar username
        varchar password
        varchar role
    }

    STUDENT {
        bigint id PK
        varchar name
        varchar department
        double salary
        bigint user_id FK
    }
```

\</div>

- One user can own multiple student records.
- Every student belongs to one user.
- Foreign key constraints maintain referential integrity.
- Passwords are stored as BCrypt hashes.

## ⚡ Getting Started

### Prerequisites

- Java JDK 17 or compatible newer version
- MySQL 8.0+
- Maven
- IntelliJ IDEA (recommended)

### 1. Clone Repository

```bash
git clone https://github.com/YOUR_GITHUB_USERNAME/student-management-system.git
cd student-management-system
```

### 2. Create Database

```sql
CREATE DATABASE student_db;
```

### 3. Configure Environment Variables

Configure these variables in your IDE Run Configuration:

```properties
DB_URL=jdbc:mysql://localhost:3306/student_db
DB_USERNAME=root
DB_PASSWORD=your_mysql_password

APP_CUSTOMER_PASSWORD=your_customer_password
APP_ADMIN_PASSWORD=your_admin_password
APP_OWNER_PASSWORD=your_owner_password
```

**Important:** Never commit actual passwords or credentials to the repository.

### 4. Run Application

```bash
mvn spring-boot:run
```

Application URL:

`http://localhost:8080`

## 📖 API Documentation

\<div align="center">

\<a href="[http://localhost:8080/swagger-ui/index.html](http://localhost:8080/swagger-ui/index.html)">

\<img src="[https://img.shields.io/badge/Explore%20API-Swagger%20UI-85EA2D?style=for-the-badge&logo=swagger&logoColor=black](https://img.shields.io/badge/Explore%20API-Swagger%20UI-85EA2D?style=for-the-badge\&logo=swagger\&logoColor=black)" />

\</a>

\</div>

Swagger UI provides interactive API documentation and supports HTTP Basic Authentication for protected endpoints.

## 🧪 Testing

- JUnit 5
- Mockito
- StudentService unit test

Additional comprehensive CRUD, security, and integration tests are planned.

## 🔮 Future Enhancements

- [ ] JWT-based authentication
- [ ] Microservices architecture
- [ ] Comprehensive unit and integration testing
- [ ] Docker containerization
- [ ] CI/CD pipeline
- [ ] Logging and monitoring improvements

## 👨‍💻 Developer

\<div align="center">

### Java Backend Developer

**Building backend applications with Java, Spring Boot and modern backend technologies.**

\<br/>

\<img src="[https://img.shields.io/badge/Java-Backend%20Development-orange?style=for-the-badge&logo=java](https://img.shields.io/badge/Java-Backend%20Development-orange?style=for-the-badge\&logo=java)" /> \<img src="[https://img.shields.io/badge/Spring%20Boot-REST%20APIs-brightgreen?style=for-the-badge&logo=springboot](https://img.shields.io/badge/Spring%20Boot-REST%20APIs-brightgreen?style=for-the-badge\&logo=springboot)" />

\<br/>\<br/>

**If you find this project useful, consider giving it a ⭐!**

\</div>

---

\<div align="center">

\<sub>Developed with ❤️ using Java & Spring Boot\</sub>

\</div>
