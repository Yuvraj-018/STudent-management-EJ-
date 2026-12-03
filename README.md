Student Management
A Java and Spring Boot REST API for managing students and the courses associated with them. The application uses Spring Data JPA to persist data in MySQL and Spring Security HTTP Basic authentication to protect its API.

Technology
Java 21
Spring Boot 4.1.1
Spring MVC for REST endpoints
Spring Data JPA and Hibernate
MySQL
Jakarta Bean Validation
Spring Security
Maven
Prerequisites
JDK 21
MySQL Server running locally
A MySQL account with permission to create and modify tables
Maven is not required separately; the project includes the Maven Wrapper.

Configure the database
Create the database used by the application:

CREATE DATABASE studentdb;
In src/main/resources/application.properties, configure the MySQL URL, username, and password for your local environment. The default URL points to localhost:3306/studentdb. Do not commit real database or application credentials; use local-only configuration or environment-specific secret management.

The application listens on port 8081. Hibernate is configured to update the schema automatically (spring.jpa.hibernate.ddl-auto=update), and SQL statements are logged during development.

Run the application
From the project root in PowerShell:

.\mvnw.cmd spring-boot:run
When startup completes, the API is available at http://localhost:8081.

The GET /hello endpoint is public. Other endpoints require HTTP Basic authentication. The configured username and password are set in application.properties; change the defaults before using the application outside a local learning environment.

API overview
The API uses JSON for student and course data. Except for GET /hello, send the configured HTTP Basic credentials with each request. Command-line clients such as curl support Basic authentication; avoid putting real passwords in shared command history.

Method	Path	Purpose
GET	/hello	Public health/example message
GET	/student	Return a sample student (not persisted)
GET	/students	List all students
GET	/students/{id}	Get a student by ID
POST	/students	Create a student
PUT	/students/{id}	Update a student's name and email
DELETE	/students/{id}	Delete a student
GET	/students/page	List students using Spring pagination parameters
GET	/students/sort/name	List students sorted by name
GET	/students/search/name/{name}	Find students by exact name
GET	/students/search/name/contains/{keyword}	Find students whose names contain a keyword
GET	/students/search/email/{email}	Find students by exact email
GET	/courses	List all courses
POST	/students/{studentId}/courses	Add a course to a student
For example, a student request body is:

{
  "name": "Asha Patel",
  "email": "asha@example.com"
}
Create a student with POST /students and Content-Type: application/json. The name and email fields are required, and the email must have a valid format. Invalid student input returns 400 Bad Request with field-level error messages. Requests to protected endpoints must include the HTTP Basic credentials configured in application.properties.

Add a course with POST /students/{studentId}/courses, for example:

{
  "courseName": "Database Systems",
  "credits": 3
}
The student ID in the path determines which student the course belongs to. If the student does not exist, the endpoint returns 404 Not Found.

The paginated endpoint accepts Spring's standard query parameters. For example, GET /students/page?page=0&size=10&sort=name,asc requests the first page of 10 students ordered by name. Page numbering starts at zero.

Architecture
The application separates HTTP handling, persistence operations, and database mapping into distinct layers:

Unable to render rich display

flowchart LR
    Client["API client"]
    Security["Spring Security<br/>HTTP Basic"]
    Controller["HelloController<br/>REST endpoints"]
    Repositories["Spring Data repositories"]
    Entities["JPA entities"]
    Database[("MySQL")]

    Client --> Security
    Security --> Controller
    Controller --> Repositories
    Repositories --> Entities
    Entities --> Database
The controller translates web requests into application operations. The repositories provide data access without requiring handwritten SQL for common CRUD and search operations. JPA/Hibernate maps Java entities to database rows. Security checks requests before they reach the controller.

Data model
One student can be associated with multiple courses. Each course belongs to one student; the relationship is represented by a foreign key on the course side. Removing a student also removes its associated courses through the configured cascade and orphan-removal behavior.

Unable to render rich display

svg element not in render tree

For more information, see https://docs.github.com/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams#creating-mermaid-diagrams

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
Implementation and request flow
For a student creation request, the work passes through the application like this:

Unable to render rich display

svg element not in render tree

For more information, see https://docs.github.com/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams#creating-mermaid-diagrams

sequenceDiagram
    actor Client
    participant Security as Spring Security
    participant Validation as Bean Validation
    participant Controller as HelloController
    participant Advice as GlobalExceptionHandler
    participant Repository as StudentRepository
    participant Database as MySQL via JPA

    Client->>Security: POST /students + JSON + credentials
    Security->>Controller: Authenticated request
    Controller->>Validation: Bind and validate name and email
    alt Request is valid
        Validation->>Controller: Validated request
        Controller->>Repository: Save student
        Repository->>Database: Insert student row
        Database-->>Repository: Persisted student
        Repository-->>Controller: Saved student
        Controller-->>Client: 200 OK + JSON
    else Request is invalid
        Validation-->>Advice: Field validation errors
        Advice-->>Client: 400 Bad Request + errors
    end
The main implementation steps are:

StudentManagementApplication is the Spring Boot entry point. Starting it creates the application context and configures the components declared in the project.
Student and Course are JPA entities. Their fields represent persisted data, and their relationship describes how courses belong to students.
StudentRepository and CourseRepository extend JpaRepository, which supplies common persistence operations. Method names in StudentRepository define exact and partial-match searches.
HelloController maps HTTP methods and paths to Java methods. It calls repositories and returns response data or status codes such as 404 Not Found when a requested record does not exist.
Student create and update requests use @Valid. Jakarta constraints check required fields and email format; GlobalExceptionHandler turns validation failures into a JSON object of field names and messages.
SecurityConfig permits unauthenticated access only to GET /hello and requires HTTP Basic authentication for other requests.
Spring Data pagination and sorting are demonstrated through dedicated student endpoints. The /students/page endpoint uses the standard page, size, and sort query parameters.
Run the tests
.\mvnw.cmd test
The tests cover application context startup, the public hello endpoint, and validation of invalid student data. Since the application uses MySQL, make sure its configured database is reachable when running the tests.

Course concepts and learning outcomes
This project practices the following concepts:

Building and running a Java application with Maven and Spring Boot.
Designing REST endpoints with Spring MVC annotations and HTTP methods.
Modeling relational data with JPA entities and a one-to-many relationship.
Using Spring Data repositories for CRUD operations, derived queries, pagination, and sorting.
Persisting application data in MySQL through Hibernate.
Validating request bodies and returning useful API error responses.
Securing endpoints with Spring Security and HTTP Basic authentication.
Testing application behavior with Spring Boot Test and MockMvc.
After working through the project, a learner should be able to trace a request from an HTTP endpoint through a controller and repository to database persistence, and understand how validation, exception handling, security, and automated tests fit into a small Spring application.
