# Student Management System

## 1. Project Description

The **Student Management System** is a REST API-based application developed using Java and Spring Boot.

It helps manage student and course information through CRUD operations. The application uses Spring Data JPA for database operations and MySQL for storing information.

It also implements input validation, exception handling, searching, sorting, pagination, and authentication using Spring Security.

This project was developed as part of the Enterprise Java laboratory (Experiments 1–9).

## 2. Technologies Used

- Java 21
- Spring Boot 4.1.1
- Spring MVC
- Spring Data JPA
- Hibernate
- MySQL 8
- Spring Security
- Maven
- Bean Validation
- IntelliJ IDEA
- cURL

## 3. Features

- Create new student records.
- Retrieve all student records.
- Retrieve a student using their ID.
- Update student information.
- Delete student records.
- Search students by exact name.
- Search students using partial names.
- Search students by email.
- Manage course information.
- Establish a One-to-Many relationship between students and courses.
- Implement pagination and sorting.
- Validate student information.
- Handle validation errors globally.
- Secure REST API endpoints using HTTP Basic Authentication.

## 4. Project Structure

```text
student-management/
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/example/ucs067/studentmanagement/
│   │   │       │
│   │   │       ├── config/
│   │   │       │   └── SecurityConfig.java
│   │   │       │
│   │   │       ├── controller/
│   │   │       │   └── HelloController.java
│   │   │       │
│   │   │       ├── exception/
│   │   │       │   └── GlobalExceptionHandler.java
│   │   │       │
│   │   │       ├── repository/
│   │   │       │   ├── StudentRepository.java
│   │   │       │   └── CourseRepository.java
│   │   │       │
│   │   │       ├── Student.java
│   │   │       ├── Course.java
│   │   │       └── StudentManagementApplication.java
│   │   │
│   │   └── resources/
│   │       └── application-example.properties
│   │
│   └── test/
│       └── java/
│
├── .gitignore
├── mvnw
├── mvnw.cmd
├── pom.xml
└── README.md
```

## 5. Database Configuration

This project uses MySQL as its database.

### Step 1: Create the Database

Open MySQL Workbench and execute:

```sql
CREATE DATABASE studentdb;
```

### Step 2: Configure Database Properties

Create a copy of `application-example.properties` and rename the copy to:

`application.properties`

Update the following properties with your own MySQL credentials:

```properties
spring.application.name=student-management
server.port=8081

spring.datasource.url=jdbc:mysql://localhost:3306/studentdb
spring.datasource.username=YOUR_MYSQL_USERNAME
spring.datasource.password=YOUR_MYSQL_PASSWORD

spring.security.user.name=YOUR_USERNAME
spring.security.user.password=YOUR_PASSWORD
```

Replace the placeholder values with your actual local credentials.

**Important:** Do not upload your real `application.properties` file or passwords to GitHub.

## 6. How to Run the Application

### Prerequisites

- Install Java 21.
- Install MySQL 8.
- Install IntelliJ IDEA or another Java IDE.
- Configure the database.

### Run Using IntelliJ IDEA

1. Open the project in IntelliJ IDEA.
2. Configure `application.properties`.
3. Make sure MySQL is running.
4. Open `StudentManagementApplication.java`.
5. Click the Run button.

The application starts at:

`http://localhost:8081`

### Run Using Maven Wrapper

Open the terminal in the project root folder and execute:

```bash
.\mvnw.cmd spring-boot:run
```

## 7. REST API Endpoints

Base URL:

`http://localhost:8081`

| HTTP Method | Endpoint | Description |
|---|---|---|
| GET | `/hello` | Display hello message |
| GET | `/student` | Retrieve student with ID 1 |
| GET | `/students` | Retrieve all students |
| POST | `/students` | Add a new student |
| GET | `/students/{id}` | Retrieve student by ID |
| PUT | `/students/{id}` | Update student information |
| DELETE | `/students/{id}` | Delete student |
| GET | `/students/search/name/{name}` | Search by exact name |
| GET | `/students/search/name/contains/{keyword}` | Search by partial name |
| GET | `/students/search/email/{email}` | Search by email |
| GET | `/students/page` | Retrieve paginated students |
| GET | `/students/sort/name` | Sort students by name |
| GET | `/courses` | Retrieve courses |
| POST | `/students/{studentId}/courses` | Assign a course to a student |

## 8. Input Validation

Bean Validation is used to validate student information.

Examples:

- `@NotBlank` – Ensures that a field is not empty.
- `@Email` – Checks whether the email address is valid.
- `@Valid` – Activates validation for incoming request data.

Invalid input is handled using `GlobalExceptionHandler`.

The application returns HTTP 400 (Bad Request) when validation fails.

## 9. Exception Handling

The application uses:

- `@RestControllerAdvice`
- `@ExceptionHandler`
- `MethodArgumentNotValidException`
- `ResponseEntity`

Validation errors are returned as JSON responses containing the field names and error messages.

## 10. Spring Security

Spring Security is implemented using HTTP Basic Authentication.

Security configuration:

- GET `/hello` is publicly accessible.
- All other requests require authentication.
- Correct credentials allow access.
- Incorrect credentials return HTTP 401 (Unauthorized).

The username and password are configured locally in `application.properties`.

## 11. Testing

The REST APIs can be tested using cURL or another API testing tool.

Example commands:

**Get all students:**

```bash
curl -i -u admin:YOUR_PASSWORD http://localhost:8081/students
```

**Get a student by ID:**

```bash
curl -i -u admin:YOUR_PASSWORD http://localhost:8081/students/1
```

**Access the public endpoint:**

```bash
curl -i http://localhost:8081/hello
```

Replace `YOUR_PASSWORD` with the password configured in your local properties file.

## 12. Key Concepts and Learning Outcomes (Experiments 1–9)

Through this project, the following Enterprise Java concepts were implemented and studied:

1. Understanding Java enterprise application development and Spring Boot.
2. Creating REST controllers and handling HTTP requests.
3. Connecting Spring Boot applications with MySQL.
4. Implementing JPA entities and entity relationships.
5. Using Spring Data JPA repositories.
6. Performing CRUD operations and custom database searches.
7. Implementing validation and global exception handling.
8. Working with pagination and sorting.
9. Implementing authentication and securing REST API endpoints using Spring Security.

## 13. Conclusion

The Student Management System demonstrates the practical implementation of Enterprise Java concepts using Spring Boot, Spring Data JPA, MySQL, and Spring Security.

This project helped develop an understanding of REST API development, database connectivity, CRUD operations, validation, exception handling, and application security.