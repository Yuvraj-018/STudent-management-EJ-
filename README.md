🎓 Student Management REST API

A robust Java and Spring Boot REST API for managing students and their associated courses. The application leverages Spring Data JPA for MySQL persistence, Jakarta Bean Validation for request integrity, and Spring Security (HTTP Basic) to protect endpoints.

📑 Table of Contents

🛠 Tech Stack

📋 Prerequisites

⚙️ Database & App Configuration

🚀 Running the Application

📡 API Overview

🏗 Architecture

🗄 Data Model

🔄 Request Lifecycle & Implementation

🧪 Running Tests

🎯 Learning Outcomes

🛠 Tech Stack

Language: Java 21

Framework: Spring Boot 4.1.1 (Spring MVC)

Data Persistence: Spring Data JPA & Hibernate

Database: MySQL

Validation: Jakarta Bean Validation

Security: Spring Security (HTTP Basic Authentication)

Build Tool: Maven (via included Maven Wrapper)

📋 Prerequisites

Before running the project locally, ensure you have the following installed:

JDK 21 or higher

MySQL Server running locally

A MySQL account with permissions to create and modify tables

Note: Maven does not need to be installed globally; this project includes the Maven Wrapper (mvnw / mvnw.cmd).

⚙️ Database & App Configuration

Create the MySQL Database:

CREATE DATABASE studentdb;


Configure Application Properties:
Open src/main/resources/application.properties and update the MySQL URL, username, and password to match your local environment (default URL points to localhost:3306/studentdb).

[!WARNING]
Security Best Practice: Never commit real database or application credentials to version control. Use local-only configuration files or environment-specific secret management.

Default Runtime Settings

Server Port: 8081

Schema Management: Hibernate is set to spring.jpa.hibernate.ddl-auto=update to automatically update database tables.

SQL Logging: Enabled during development for query visibility.

🚀 Running the Application

From the project root directory, run the application using the Maven Wrapper:

Windows (PowerShell):

.\mvnw.cmd spring-boot:run


macOS / Linux:

./mvnw spring-boot:run


Once startup completes, the API will be accessible at http://localhost:8081.

[!NOTE]

GET /hello is publicly accessible without authentication.

All other endpoints require HTTP Basic Authentication using the credentials defined in application.properties. Be sure to change the default credentials before deploying outside a local learning environment.

📡 API Overview

The API communicates using application/json. Except for GET /hello, include your HTTP Basic credentials with every request (avoid placing plain-text passwords in shared terminal histories).

Endpoints Reference

Method

Endpoint

Auth Required

Purpose

GET

/hello

❌

Public health / example message

GET

/student

✅

Return a sample student (not persisted)

GET

/students

✅

List all students

GET

/students/{id}

✅

Get a specific student by ID

POST

/students

✅

Create a new student

PUT

/students/{id}

✅

Update an existing student's name and email

DELETE

/students/{id}

✅

Delete a student (cascades to courses)

GET

/students/page

✅

List students using Spring pagination

GET

/students/sort/name

✅

List students sorted by name

GET

/students/search/name/{name}

✅

Find students by exact name

GET

/students/search/name/contains/{keyword}

✅

Find students whose names contain a keyword

GET

/students/search/email/{email}

✅

Find students by exact email

GET

/courses

✅

List all courses

POST

/students/{studentId}/courses

✅

Enroll a student in a new course

Example Payloads

1. Create a Student (POST /students)

Both name and email are required, and email must be valid. Invalid inputs return 400 Bad Request with field-level error details.

{
  "name": "Asha Patel",
  "email": "asha@example.com"
}


2. Add a Course to a Student (POST /students/{studentId}/courses)

Associates the course with the specified {studentId}. Returns 404 Not Found if the student does not exist.

{
  "courseName": "Database Systems",
  "credits": 3
}


3. Pagination & Sorting (GET /students/page)

Supports standard Spring Data query parameters (zero-indexed page numbers):

GET /students/page?page=0&size=10&sort=name,asc


🏗 Architecture

The application enforces a clean separation of concerns across security, web routing, data access, and persistence layers:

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


Security Layer: Intercepts and authenticates incoming requests before they reach the controller.

Controller Layer: Translates HTTP requests into application actions and formats responses.

Repository Layer: Abstracts database operations without requiring boilerplate SQL.

Entity / ORM Layer: Maps Java domain objects to relational database tables via Hibernate.

🗄 Data Model

The domain uses a One-to-Many relationship: one Student can enroll in multiple Course records, while each Course belongs to a single Student via a foreign key (student_id). Deleting a student automatically deletes their associated courses via JPA cascade and orphan-removal rules.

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


🔄 Request Lifecycle & Implementation

The sequence diagram below illustrates how a POST /students request flows through authentication, validation, exception handling, and persistence:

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


Key Components

StudentManagementApplication: The Spring Boot entry point that initializes the application context.

Student & Course: JPA entities defining persisted fields and the @OneToMany / @ManyToOne mapping.

StudentRepository & CourseRepository: Extend JpaRepository to provide standard CRUD operations alongside derived query methods for exact and partial searches.

HelloController: Maps HTTP routes to Java handlers and returns appropriate HTTP status codes (e.g., 200 OK, 404 Not Found).

GlobalExceptionHandler: Intercepts @Valid Jakarta Bean Validation failures and transforms them into clean JSON error maps.

SecurityConfig: Configures HTTP Basic authentication, permitting unauthenticated access exclusively to GET /hello.

🧪 Running Tests

Execute the automated test suite using the Maven Wrapper:

Windows (PowerShell):

.\mvnw.cmd test


macOS / Linux:

./mvnw test


The test suite verifies application context startup, public access to /hello, and validation error handling for malformed student requests.

[!IMPORTANT]
Because the integration tests connect to MySQL, ensure your local MySQL instance is running and reachable before executing tests.

🎯 Learning Outcomes

Working through this project reinforces core backend engineering concepts in the Spring ecosystem:

[x] Building and running a Java 21 application with Spring Boot and Maven Wrapper.

[x] Designing RESTful endpoints with Spring MVC annotations and HTTP semantics.

[x] Modeling relational data and cascading lifecycles with JPA/Hibernate.

[x] Leveraging Spring Data JPA for CRUD, derived search queries, pagination, and sorting.

[x] Enforcing input integrity with Jakarta Bean Validation and @RestControllerAdvice error handling.

[x] Securing REST APIs with Spring Security and HTTP Basic Authentication.

[x] Writing automated endpoint and validation tests using Spring Boot Test and MockMvc.
