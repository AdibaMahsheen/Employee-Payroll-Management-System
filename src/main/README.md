# Employee Payroll Management System

## Project Overview
The Employee Payroll Management System is a Java-based project designed to support employee information management and payroll-related operations.

The project includes an existing Java application and a Spring Boot web application foundation named **PayrollDesk**.

## Technologies Used
- Java
- Spring Boot
- Maven
- MySQL
- Spring Data JPA
- Thymeleaf
- HTML and CSS

## Project Structure

```text
Task4-Employee-Payroll-System/
│
├── src/
│   └── Java application source files
│
├── website/
│   ├── src/
│   ├── pom.xml
│   └── application.properties
│
├── employees.txt
└── README.md
```

## Current Web Application
The PayrollDesk web application currently provides a homepage with sections for:

- Employees
- Attendance
- Leave
- Payroll
- Reports
- Administrator Access

The Spring Boot application is configured to run locally on port 8080.

## How to Run the Web Application

1. Install Java, Maven and MySQL.
2. Configure the database connection in `website/src/main/resources/application.properties`.
3. Open the terminal inside the `website` directory.
4. Run:

```bash
mvn spring-boot:run
```

5. Open your browser and visit:

```text
http://localhost:8080
```

## Database
MySQL is used as the database. The configured database name is `payroll_db`.

Update the database username and password in `application.properties` according to your local MySQL configuration.

## Project Status
The Java application and Spring Boot web application foundation are available. The web homepage is running, while the individual management modules are planned for further development.

## Author
Developed as part of a Java Internship Project.
