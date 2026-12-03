# 🎓 Student Management REST API

A robust **Student Management REST API** built using Java 21 and Spring Boot. The application provides RESTful endpoints to manage students and their associated courses, with persistent MySQL storage, request validation, and endpoint security.

Built with **Spring Data JPA, Hibernate, Jakarta Bean Validation, and Spring Security**, this project demonstrates core backend development concepts, including CRUD operations, relational data modeling, pagination, sorting, exception handling, and HTTP Basic Authentication.

---

## 📑 Table of Contents

- [Tech Stack](#-tech-stack)
- [Prerequisites](#-prerequisites)
- [Database & Configuration](#-database--configuration)
- [Running the Application](#-running-the-application)
- [API Overview](#-api-overview)
- [Architecture](#-architecture)
- [Data Model](#-data-model)
- [Request Lifecycle & Implementation](#-request-lifecycle--implementation)
- [Running Tests](#-running-tests)
- [Learning Outcomes](#-learning-outcomes)

---

## 🛠 Tech Stack

| Technology | Purpose |
|---|---|
| Java 21 | Programming Language |
| Spring Boot 4.1.1 | Application Framework |
| Spring MVC | REST API Development |
| Spring Data JPA | Database Access & ORM Integration |
| Hibernate | Object-Relational Mapping |
| MySQL | Relational Database |
| Jakarta Bean Validation | Request Validation |
| Spring Security | HTTP Basic Authentication |
| Maven Wrapper | Build & Dependency Management |
| JUnit & Spring Boot Test | Automated Testing |

---

## 📋 Prerequisites

Before running the application, ensure you have:

- **JDK 21** or higher
- **MySQL Server** installed and running
- A MySQL account with database creation and modification permissions

> **Note:** Maven does not need to be installed globally. The project includes the Maven Wrapper (`mvnw` / `mvnw.cmd`).

---

## ⚙️ Database & Configuration

### 1. Create the Database

Execute the following SQL command in MySQL:

```sql
CREATE DATABASE studentdb;
```

### 2. Configure Application Properties

Navigate to:

`src/main/resources/application.properties`

Update the database connection details according to your local MySQL configuration.

Example:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/studentdb
spring.datasource.username=your_username
spring.datasource.password=your_password

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

server.port=8081
```

> [!WARNING]
> **Security Best Practice:** Never commit actual database credentials or application secrets to version control. Use environment variables or externalized configuration for sensitive values.

### Default Runtime Settings

| Configuration | Value |
|---|---|
| Server Port | `8081` |
| Database | `studentdb` |
| Schema Management | `update` |
| SQL Logging | Enabled |
| Authentication | HTTP Basic |

---

## 🚀 Running the Application

Clone the repository:

```bash
git clone <your-repository-url>
cd <project-directory>
```

Run the application using the Maven Wrapper.

**Windows (PowerShell):**

```powershell
.\mvnw.cmd spring-boot:run
```

**macOS / Linux:**

```bash
./mvnw spring-boot:run
```

Once the application starts successfully, the API will be available at:

**http://localhost:8081**

> [!NOTE]
> - `GET /hello` is publicly accessible without authentication.
> - All other endpoints require HTTP Basic Authentication.
> - Use the credentials configured in your application properties.
> - Change default credentials before deploying outside a local development environment.

---

## 📡 API Overview

The API communicates using `application/json`.

Except for `GET /hello`, all endpoints require HTTP Basic Authentication.

### Endpoints Reference

| Method | Endpoint | Authentication | Description |
|---|---|---|---|
| GET | `/hello` | ❌ Public | Public health/example message |
| GET | `/student` | ✅ Required | Return a sample student (not persisted) |
| GET | `/students` | ✅ Required | Retrieve all students |
| GET | `/students/{id}` | ✅ Required | Retrieve a student by ID |
| POST | `/students` | ✅ Required | Create a new student |
| PUT | `/students/{id}` | ✅ Required | Update student name and email |
| DELETE | `/students/{id}` | ✅ Required | Delete a student and associated courses |
| GET | `/students/page` | ✅ Required | Retrieve paginated students |
| GET | `/students/sort/name` | ✅ Required | Retrieve students sorted by name |
| GET | `/students/search/name/{name}` | ✅ Required | Search by exact name |
| GET | `/students/search/name/contains/{keyword}` | ✅ Required | Search names containing a keyword |
| GET | `/students/search/email/{email}` | ✅ Required | Search by exact email |
| GET | `/courses` | ✅ Required | Retrieve all courses |
| POST | `/students/{studentId}/courses` | ✅ Required | Enroll a student in a course |

### Example Requests

#### 1. Create a Student

**POST** `/students`

Request Body:

```json
{
  "name": "Asha Patel",
  "email": "asha@example.com"
}
```

Both fields are mandatory, and the email must follow a valid email format.

Invalid requests return `400 Bad Request` with field-level validation errors.

#### 2. Add a Course to a Student

**POST** `/students/{studentId}/courses`

Request Body:

```json
{
  "courseName": "Database Systems",
  "credits": 3
}
```

Associates a new course with the specified student.

Returns `404 Not Found` if the requested student does not exist.

#### 3. Pagination & Sorting

**GET** `/students/page`

Supports standard Spring Data pagination and sorting parameters.

Example:

```http
GET /students/page?page=0&size=10&sort=name,asc
```

| Parameter | Description |
|---|---|
| `page` | Zero-indexed page number |
| `size` | Number of records per page |
| `sort` | Field and sorting direction |

Example sorting options:

```http
/students/page?page=0&size=5&sort=name,asc
/students/page?page=0&size=5&sort=name,desc
```

---

## 🏗 Architecture

The application follows a layered architecture that separates security, request handling, data access, and persistence responsibilities.

```mermaid
flowchart LR
    Client["API Client"]
    Security["Spring Security<br/>(HTTP Basic)"]
    Controller["HelloController<br/>(REST Endpoints)"]
    Repositories["Spring Data<br/>Repositories"]
    Entities["JPA Entities"]
    Database[("MySQL")]

    Client --> Security
    Security --> Controller
    Controller --> Repositories
    Repositories --> Entities
    Entities --> Database
```

### Layer Responsibilities

| Layer | Responsibility |
|---|---|
| Security Layer | Authenticates incoming requests before controller execution |
| Controller Layer | Handles HTTP requests and returns API responses |
| Repository Layer | Provides database operations through Spring Data JPA |
| Entity Layer | Defines domain objects and relational mappings |
| Database Layer | Stores persistent student and course records |

---

## 🗄 Data Model

The application uses a **One-to-Many relationship** between Student and Course entities.

- One student can enroll in multiple courses.
- Each course belongs to exactly one student.
- The `student_id` foreign key maintains the relationship.
- Deleting a student automatically deletes their associated courses through JPA cascade and orphan-removal configuration.

### Entity Relationship Diagram

```mermaid
erDiagram
    STUDENT ||--o{ COURSE : enrolls_in

    STUDENT {
        int id PK
        string name
        string email
    }

    COURSE {
        int id PK
        string courseName
        int credits
        int student_id FK
    }
```

---

## 🔄 Request Lifecycle & Implementation

The following sequence diagram illustrates how a `POST /students` request moves through the application, from authentication and validation to database persistence.

```mermaid
sequenceDiagram
    actor Client
    participant Security as Spring Security
    participant Validation as Bean Validation
    participant Controller as HelloController
    participant Advice as GlobalExceptionHandler
    participant Repository as StudentRepository
    participant Database as MySQL via JPA

    Client->>Security: POST /students + JSON + Credentials
    Security->>Controller: Authenticated request
    Controller->>Validation: Bind and validate name & email

    alt Request is valid
        Validation->>Controller: Validated request
        Controller->>Repository: Save student
        Repository->>Database: Insert student row
        Database-->>Repository: Persisted student
        Repository-->>Controller: Saved student
        Controller-->>Client: 200 OK + JSON
    else Request is invalid
        Validation-->>Advice: Field validation errors
        Advice-->>Client: 400 Bad Request + Error JSON
    end
```

### Key Components

| Component | Responsibility |
|---|---|
| `StudentManagementApplication` | Main Spring Boot entry point that initializes the application context |
| `Student` | JPA entity representing student records |
| `Course` | JPA entity representing courses and their relationship with students |
| `StudentRepository` | Provides student CRUD operations and derived query methods |
| `CourseRepository` | Handles course persistence and retrieval |
| `HelloController` | Maps REST endpoints to application operations |
| `GlobalExceptionHandler` | Handles validation exceptions and returns structured JSON errors |
| `SecurityConfig` | Configures HTTP Basic authentication and public endpoint access |

### Implementation Highlights

- **RESTful API Design:** Uses HTTP methods and resource-oriented endpoints for student and course management.
- **JPA Relationships:** Implements `@OneToMany` and `@ManyToOne` mappings to maintain relational integrity.
- **Derived Query Methods:** Uses Spring Data JPA method naming conventions for exact and partial searches.
- **Pagination & Sorting:** Leverages Spring Data's `Pageable` and `Sort` capabilities.
- **Request Validation:** Uses Jakarta Bean Validation annotations with `@Valid`.
- **Global Exception Handling:** Centralizes validation error handling through `@RestControllerAdvice`.
- **Endpoint Security:** Uses Spring Security HTTP Basic authentication with explicitly permitted public access to `GET /hello`.

---

## 🧪 Running Tests

Execute the automated test suite using the Maven Wrapper.

**Windows (PowerShell):**

```powershell
.\mvnw.cmd test
```

**macOS / Linux:**

```bash
./mvnw test
```

### Test Coverage

The test suite verifies:

- Application context startup.
- Public accessibility of the `/hello` endpoint.
- Validation error handling for malformed student requests.

> [!IMPORTANT]
> Integration tests connect to MySQL. Ensure your local MySQL instance is running and the database configuration is correct before executing the tests.

---

## 🎯 Learning Outcomes

This project reinforces essential backend engineering concepts within the Java Spring ecosystem.

- [x] Building and running Java 21 applications using Spring Boot and Maven Wrapper.
- [x] Designing RESTful APIs using Spring MVC and HTTP semantics.
- [x] Implementing CRUD operations for relational database entities.
- [x] Modeling entity relationships using JPA and Hibernate.
- [x] Managing cascading operations and entity lifecycles.
- [x] Using Spring Data JPA for derived queries, pagination, and sorting.
- [x] Enforcing request integrity through Jakarta Bean Validation.
- [x] Implementing centralized exception handling with `@RestControllerAdvice`.
- [x] Securing REST endpoints using Spring Security and HTTP Basic Authentication.
- [x] Writing automated tests using Spring Boot Test and MockMvc.

---

## 👨‍💻 Author

Developed as a hands-on project to explore Java backend development and build a practical understanding of the Spring Boot ecosystem.

---

⭐ If you find this project useful, consider giving it a star!
