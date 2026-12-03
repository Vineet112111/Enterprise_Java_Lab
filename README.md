# Enterprise Java Lab — Student Management API

A Spring Boot backend application developed across **Lab Experiments 1 to 9** for managing students and their enrolled courses. The project demonstrates how a production-style REST service is built in stages: starting from environment setup and basic HTTP routing, moving to MySQL persistence with JPA, and finishing with validation, automated integration tests, and HTTP Basic security.

---

## 1. Project Overview

The application exposes a RESTful web service on port `8081` that allows authenticated users to create, view, search, paginate, sort, update, and delete student records, as well as assign courses to individual students.

### Architecture & Layers
- **Model / Entity Layer (`Student`, `Course`):** Defines database tables (`students`, `course`), a bidirectional `@OneToMany` / `@ManyToOne` relationship, and Jakarta Bean Validation constraints.
- **Repository Layer (`StudentRepository`, `CourseRepository`):** Uses Spring Data JPA (`JpaRepository`) for database CRUD operations, derived queries, sorting, and pagination.
- **Controller Layer (`HelloController`):** Handles incoming HTTP requests, maps JSON request/response bodies, and returns appropriate HTTP status codes (`200`, `400`, `401`, `404`).
- **Exception Layer (`GlobalExceptionHandler`):** Intercepts validation failures via `@RestControllerAdvice` and formats field-level error responses.
- **Security Layer (`SecurityConfig`):** Protects API routes using Spring Security's `SecurityFilterChain` with HTTP Basic authentication.

---

## 2. Repository Organization

```text
student-management-main/
├── .mvn/wrapper/
│   └── maven-wrapper.properties
├── src/
│   ├── main/
│   │   ├── java/com/example/ucs067/studentmanagement/
│   │   │   ├── config/
│   │   │   │   └── SecurityConfig.java
│   │   │   ├── controller/
│   │   │   │   └── HelloController.java
│   │   │   ├── exception/
│   │   │   │   └── GlobalExceptionHandler.java
│   │   │   ├── repository/
│   │   │   │   ├── CourseRepository.java
│   │   │   │   └── StudentRepository.java
│   │   │   ├── Course.java
│   │   │   ├── Student.java
│   │   │   └── StudentManagementApplication.java
│   │   └── resources/
│   │       └── application.properties
│   └── test/
│       └── java/com/example/ucs067/studentmanagement/
│           └── StudentManagementApplicationTests.java
├── .gitattributes
├── .gitignore
├── mvnw
├── mvnw.cmd
├── pom.xml
└── README.md
```

---

## 3. Implementation Steps (Experiments 1–9)

| Exp. | Milestone | What Was Implemented |
| :--- | :--- | :--- |
| **1** | **Development Environment** | Installed and verified JDK, IntelliJ IDEA, Apache Maven, and MySQL Server/CLI on Windows. |
| **2** | **Spring Boot Setup & Greeting Route** | Initialized the Maven project (`com.example.ucs067.studentmanagement`), configured `server.port=8081`, and built `GET /hello` in `HelloController`. |
| **3** | **In-Memory CRUD Operations** | Created the `Student` model and implemented `GET`, `POST`, `PUT`, and `DELETE` endpoints backed by an in-memory `ArrayList` with `ResponseEntity` status handling. |
| **4** | **MySQL & Spring Data JPA** | Created the `studentdb` database, added `spring-boot-starter-data-jpa` and `mysql-connector-j`, annotated `Student` as an `@Entity`, and replaced the list with `StudentRepository`. |
| **5** | **Search, Pagination & Sorting** | Added derived query methods (`findByName`, `findByNameContaining`, `findByEmail`) and exposed `/students/page` (`Pageable`) and `/students/sort/name` (`Sort`). |
| **6** | **One-to-Many Mapping** | Added `Course` and `CourseRepository` with `@OneToMany` / `@ManyToOne` (`student_id` FK), `CascadeType.ALL`, and `@JsonManagedReference` / `@JsonBackReference` to avoid JSON recursion. |
| **7** | **Validation & Error Handling** | Enabled `@NotBlank` and `@Email` on `Student`, added `@Valid` to request bodies, and built `GlobalExceptionHandler` to return clean `400 Bad Request` JSON maps. |
| **8** | **Auto-Increment & Testing** | Migrated `Student` primary keys to `GenerationType.IDENTITY`, verified endpoints via `cURL`, and wrote `MockMvc` integration tests in `StudentManagementApplicationTests`. |
| **9** | **API Security** | Added `spring-boot-starter-security`, configured credentials in `application.properties`, and defined `SecurityConfig` to leave `/hello` public while securing `/students/**` and `/courses/**`. |

---

## 4. Key Concepts & Learning Outcomes

Through completing Experiments 1–9, the following core Enterprise Java concepts were practiced:

- **Layered REST Architecture:** Separating data models, persistence repositories, web controllers, security config, and exception handlers into dedicated packages.
- **ORM & Relational Mapping:** Mapping Java objects to MySQL tables using JPA annotations (`@Entity`, `@Table`, `@Id`, `@GeneratedValue`) and managing parent-child relationships (`@OneToMany` / `@ManyToOne`) without circular JSON serialization.
- **Spring Data Abstractions:** Leveraging `JpaRepository`, derived method-name queries, `Pageable`, and `Sort` to eliminate boilerplate SQL.
- **Defensive API Design:** Validating incoming payloads with Jakarta Bean Validation (`@Valid`, `@NotBlank`, `@Email`) and standardizing error responses using `@RestControllerAdvice`.
- **Automated Integration Testing:** Using `@SpringBootTest` and `MockMvc` to test HTTP status codes and JSON validation responses automatically.
- **Stateless API Security:** Configuring `SecurityFilterChain` with HTTP Basic authentication and route-level authorization rules.

---

## 5. Endpoints Summary

- **Public:** `GET /hello`
- **Students (Auth required):**
  - `GET /students` — fetch all students and enrolled courses
  - `GET /students/{id}` — fetch student by ID
  - `GET /students/page?page=0&size=2` — paginated results
  - `GET /students/sort/name` — sorted alphabetically by name
  - `GET /students/search/name/{name}` — exact name match
  - `GET /students/search/name/contains/{keyword}` — partial name match
  - `GET /students/search/email/{email}` — email lookup
  - `POST /students` — create student (validated)
  - `PUT /students/{id}` — update student (validated)
  - `DELETE /students/{id}` — delete student and cascaded courses
- **Courses (Auth required):**
  - `GET /courses` — list all courses
  - `POST /students/{studentId}/courses` — add a course to a student

---

## 6. How to Run & Test the Application

### Prerequisites
- **Java 21+** (or newer JDK configured in IntelliJ / `JAVA_HOME`)
- **MySQL 8.x** running on port `3306`

### Step 1: Clone the Repository
```bash
git clone https://github.com/Vineet112111/Enterprise_Java_Lab.git
```

### Step 2: Create the Database
Open MySQL CLI or Workbench and create the schema:
```sql
CREATE DATABASE studentdb;
```

### Step 3: Update Database Credentials
Edit `src/main/resources/application.properties` if your MySQL username or password differs:
```properties
spring.datasource.url=jdbc:mysql://localhost:3306/studentdb
spring.datasource.username=root
spring.datasource.password=YOUR_MYSQL_PASSWORD
```

### Step 4: Start the Server
Run `StudentManagementApplication.java` from IntelliJ IDEA, or start it from the project root using the Maven wrapper:
```cmd
mvnw.cmd spring-boot:run
```
Once started, the API is available at `http://localhost:8081`.

### Step 5: Run Automated Tests
```cmd
mvnw.cmd test
```

### Step 6: Verify Endpoints (`cURL`)
```cmd
curl http://localhost:8081/hello
curl -i -u admin:admin123 http://localhost:8081/students
curl -i -u admin:admin123 -X POST http://localhost:8081/students -H "Content-Type: application/json" -d "{\"name\":\"Vineet Yadav\",\"email\":\"vineet@example.com\"}"
```

---

## Author
**Vineet** — [@Vineet112111](https://github.com/Vineet112111)
