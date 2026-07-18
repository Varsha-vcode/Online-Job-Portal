# JPM - Job Portal Management System

JPM is a robust, full-featured web application designed to connect job seekers (Students) and employers. Built using **Spring Boot**, **Spring Security**, **Spring Data JPA**, and **Thymeleaf**, the application offers a secure, role-based dashboard system for Students, Employers, and Administrators.

---

## 🚀 Features

### 👤 Role-Based Portals & Dashboards

1. **Student (Job Seeker)**
   * Browse and search available job openings.
   * View detailed job descriptions, requirements, and salaries.
   * Apply to jobs and track application status (**Pending**, **Accepted**, **Rejected**).
   * Manage profile/dashboard.

2. **Employer**
   * Post new job listings with descriptions, location, and salary info.
   * View all posted jobs and track how many candidates have applied.
   * Review job applications, view applicant profiles, and **Accept** or **Reject** applications.

3. **Administrator**
   * Oversee the platform.
   * View platform metrics (total users, total jobs, total applications).
   * Manage users, jobs, and job applications.

---

## 🛠️ Technology Stack

* **Backend:** Java 21, Spring Boot 3.2.5 (Spring MVC, Spring Security, Spring Data JPA)
* **Frontend:** Thymeleaf template engine, HTML5, CSS3, JavaScript
* **Database:** H2 In-Memory Database (fully persistent per session)
* **Validation:** Hibernate Validator for form validations
* **Build Tool:** Maven

---

## 📂 Project Structure

```text
src/main/java/com/jobportal/jpm/
├── config/          # Spring Security & Custom User Details config
├── controller/      # Web controllers handling user requests (Admin, Employer, Auth, etc.)
├── model/           # JPA Entities (User, Job, Application, Role)
├── repository/      # Spring Data JPA repositories
└── service/         # Business logic layer
```

---

## ⚙️ Getting Started

### Prerequisites
* **Java Development Kit (JDK) 21** or higher.
* **Maven** (optional, wrapper is included).

### Run the Application
1. Clone the repository and navigate to the project directory:
   ```bash
   cd JPM
   ```
2. Run the application using the Maven wrapper:
   * **Windows:**
     ```powershell
     ./mvnw spring-boot:run
     ```
   * **macOS/Linux:**
     ```bash
     chmod +x mvnw
     ./mvnw spring-boot:run
     ```
3. Open your browser and go to: **[http://localhost:8080](http://localhost:8080)**

---

## 🗄️ Database Console (H2)

You can view the in-memory H2 database directly through the browser.

* **URL:** **[http://localhost:8080/h2-console](http://localhost:8080/h2-console)**
* **Driver Class:** `org.h2.Driver`
* **JDBC URL:** `jdbc:h2:mem:jobdb`
* **User Name:** `sa`
* **Password:** *(leave blank)*

---

## 🔑 Pre-loaded Test Accounts

The application automatically seeds the database with the following demo users (see [data.sql](src/main/resources/data.sql)):

| Role | Email | Password |
| :--- | :--- | :--- |
| **Admin** | `admin@jpm.com` | `password` |
| **Employer** | `employer@tech.com` | `password` |
| **Student** | `student@student.com` | `password` |