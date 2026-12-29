 # Employee Payroll Management System

## 📌 Project Overview

The **Employee Payroll Management System** is a Java-based project developed to support employee information management and payroll-related operations.

The project includes a Java application and a Spring Boot web application called **PayrollDesk**, designed with a clean and user-friendly interface.

## 🚀 Technologies Used

- Java
- Spring Boot
- Maven
- MySQL
- Spring Data JPA
- Thymeleaf
- HTML
- CSS

## ✨ Project Modules

The PayrollDesk homepage provides navigation sections for:

- **Employees** – Employee management section.
- **Attendance** – Attendance management section.
- **Leave** – Leave management section.
- **Payroll** – Payroll management section.
- **Reports** – Reports section.
- **Access** – Administrator access section.

*Note: The homepage is currently implemented. Individual management modules are planned for further development.*

## 📸 Website Screenshots


### Homepage

![PayrollDesk Homepage](screenshots/homepage.png)

### Dashboard

![PayrollDesk Dashboard](screenshots/dashboard.png)

### Employee Management

![Employee Management](screenshots/employee.png)

## 📂 Project Structure

```text
Task4-Employee-Payroll-System/
│
├── src/
│   └── Java application source files
│
├── website/
│   ├── src/
│   │   └── main/
│   │       ├── java/
│   │       └── resources/
│   ├── pom.xml
│   └── application.properties
│
├── screenshots/
│   ├── homepage.png
│   ├── dashboard.png
│   └── employee.png
│
├── .gitignore
└── README.md
```

## ⚙️ Installation and Setup

### Prerequisites

Make sure the following software is installed:

- Java JDK
- Apache Maven
- MySQL Server
- Visual Studio Code or any Java IDE

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Open the Project

Open the project folder in Visual Studio Code.

### Step 3: Configure MySQL

Create a MySQL database:

```sql
CREATE DATABASE payroll_db;
```

Configure your database username and password in:

`website/src/main/resources/application.properties`

Do not upload actual database credentials to GitHub.

### Step 4: Run the Application

Open the terminal inside the `website` folder and execute:

```bash
mvn spring-boot:run
```

### Step 5: Open in Browser

Visit:

```text
http://localhost:8080
```

## 🗄️ Database

- Database: MySQL
- Database name: `payroll_db`
- Database connectivity is configured through Spring Data JPA.

## 🎯 Project Objective

The main objective of this project is to develop a Java-based employee payroll management application and provide a foundation for managing employee information and payroll operations.

## 👩‍💻 Author

Developed as part of a **Java Internship Project**.

## 📄 License

This project is developed for educational and internship purposes.
