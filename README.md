# Student Management System

A RESTful Student Management System built using **Java, Spring Boot, Spring Data JPA, Spring Security, and MySQL**. This application allows users to manage student records and their associated courses through REST APIs.

## Features

- Create and retrieve student records
- Manage student information (name and email)
- Associate multiple courses with a student
- Manage course details (course name and credits)
- MySQL database integration using Spring Data JPA
- Automatic ID generation
- Request validation
- HTTP Basic Authentication using Spring Security

## Tech Stack

| Technology | Purpose |
|---|---|
| Java | Backend programming |
| Spring Boot | Application framework |
| Spring Data JPA | Database operations |
| Spring Security | Authentication and authorization |
| MySQL | Relational database |
| Maven | Dependency management |
| REST API | Client-server communication |

## Project Structure

```text
student-management/
├── src/
│   ├── main/
│   │   ├── java/com/example/ucs067/studentmanagement/
│   │   │   ├── config/
│   │   │   ├── controller/
│   │   │   ├── entity/
│   │   │   ├── repository/
│   │   │   ├── service/
│   │   │   └── StudentManagementApplication.java
│   │   └── resources/
│   │       └── application.properties
│   └── test/
├── .gitignore
├── pom.xml
└── README.md
```

*Note: Update the folder names above if your actual package structure differs.*

## Requirements

- Java (version compatible with your Spring Boot configuration)
- MySQL
- Maven

## Setup and Installation

### 1. Clone the repository

```bash
git clone https://github.com/Mohitkumar-68/EJ-Student-Management
cd student-management
```

### 2. Create the MySQL database

```sql
CREATE DATABASE studentdb;
```

### 3. Configure environment variables

Set the following environment variables before running the application:

| Variable | Description |
|---|---|
| DB_USERNAME | MySQL username |
| DB_PASSWORD | MySQL password |
| APP_USERNAME | Application login username |
| APP_PASSWORD | Application login password |

### 4. Run the application

Using Maven:

```bash
mvn spring-boot:run
```

The application will start at:

```text
http://localhost:8081
```

## API Endpoints

Base URL: `http://localhost:8081`

| Method | Endpoint | Description |
|---|---|---|
| GET | `/hello` | Test endpoint |
| GET | `/students/{id}` | Retrieve a student by ID |
| POST | `/students` | Create a new student |

**Authentication:** HTTP Basic Authentication is enabled. Only explicitly permitted endpoints can be accessed without authentication.

### Example: Create a Student

**POST** `/students`

Request Body:

```json
{
  "name": "Karan Verma",
  "email": "karan@example.com"
}
```

## Database Relationship

A student can have multiple courses.

- One Student → Many Courses
- Each Course → One Student

This relationship is implemented using JPA's `@OneToMany` and `@ManyToOne` annotations.

## Future Improvements

- Update and delete student records
- Complete CRUD operations for courses
- Pagination and sorting
- Improved exception handling
- Role-based authorization
- API documentation using Swagger/OpenAPI

## Author

**M**

Student Management System — built as a learning project to explore Java backend development and REST APIs.
