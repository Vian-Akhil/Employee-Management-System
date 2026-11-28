# Employee Management System

A role-based web application for managing core employee operations, including employee records, attendance, leave, shifts, performance reviews, notifications, and operational reports.

> **Project context:** Academic group project developed for a Software Engineering course at SLIIT. Update this section with your team members, your individual contribution, and project status before sharing it with recruiters.

## At a glance

| | |
|---|---|
| **Application type** | Server-rendered web application |
| **Backend** | Java 17, Spring Boot 3 |
| **Web UI** | Thymeleaf, HTML, CSS |
| **Persistence** | Spring Data JPA / Hibernate |
| **Database** | Microsoft SQL Server |
| **Build** | Maven |
| **Security** | Spring Security, role-based access control |
| **Reporting** | CSV and Excel export |

## What it does

The system brings common HR and employee workflows into one web application:

- **Employee records:** create and manage full-time and contract employee records, search/filter employees, view profiles, and manage employee documents.
- **Attendance:** record and manage attendance, browse attendance calendars, and prepare attendance reports.
- **Leave management:** submit and review leave requests, track leave balances, and view leave reports.
- **Shift scheduling:** create day and overnight shifts, view calendars and team rosters, and request, approve, or reject shift swaps. The service layer includes shift conflict checks.
- **Performance management:** manage quarterly and annual reviews, KPIs, and performance dashboards.
- **Notifications:** manage in-app notifications and notification preferences. Email, SMS, and push delivery handler classes are present; external delivery providers need configuration before those channels can be used.
- **Dashboards and reports:** provide role-oriented dashboards, alerts, attendance and leave reporting, plus CSV and Excel exports.
- **Account access:** provide sign-in, profile management, password reset screens, and access rules for different user roles.

## Roles and access

The application defines **Employee**, **Manager**, **HR**, and **Admin** roles. Access to employee administration, approvals, reports, alerts, and other areas is restricted according to role in the Spring Security configuration.

## Technology and architecture

The application follows a conventional Spring MVC structure:

- **Controllers** handle web routes and connect requests to application services.
- **Services** contain workflows for employees, leave, shifts, performance, notifications, and user management.
- **Repositories** use Spring Data JPA to access persisted records.
- **Domain models** represent employee, user, attendance, leave, shift, notification, and performance data.
- **Thymeleaf templates** render the server-side user interface.

Key libraries include Spring Boot Web, Thymeleaf, Spring Security, Spring Data JPA, Bean Validation, Microsoft SQL Server JDBC, Apache POI, and Lombok.

## Run locally

### Prerequisites

- Java 17
- Maven
- Microsoft SQL Server running locally or remotely
- A database named `emsdb` (the included `database-setup.sql` can create it)

### Configure the database

Set connection details through environment variables before starting the application. Spring Boot recognizes these environment variable names:

```text
SPRING_DATASOURCE_URL
SPRING_DATASOURCE_USERNAME
SPRING_DATASOURCE_PASSWORD
```

For example, in PowerShell:

```powershell
$env:SPRING_DATASOURCE_URL = "jdbc:sqlserver://localhost:1433;databaseName=emsdb;encrypt=true;trustServerCertificate=true"
$env:SPRING_DATASOURCE_USERNAME = "your_sql_server_user"
$env:SPRING_DATASOURCE_PASSWORD = "your_database_password"
```

The current application configuration contains local database and demo account values. Replace those values with environment-based configuration before deploying or publishing a public repository. Never use development credentials in a production environment.

### Start the app

From the directory containing `pom.xml`:

```powershell
mvn spring-boot:run
```

The configured server port is **8082**. Open [http://localhost:8082](http://localhost:8082) in a browser. Database tables are configured to be created or updated by Hibernate on startup.

> Demo users are configured in the source code for development. Use only local test data and change or remove all sample credentials before making the application publicly accessible.

## Repository layout

```text
src/main/java/com/example/ems/
├── config/        # Application and security configuration
├── controller/    # MVC route handlers
├── domain/        # JPA entities and domain models
├── repository/    # Data access interfaces
└── service/       # Application workflows and notification handlers

src/main/resources/
├── templates/     # Thymeleaf pages
├── static/        # CSS and static assets
└── application.properties

database-setup.sql
pom.xml
```

## Known project setup notes

- Microsoft SQL Server is the configured database; the included SQL script creates the `emsdb` database.
- External email, SMS, and push services require provider credentials and configuration.
- Confirm all role restrictions and routes before using this as a production HR system.
- No automated test files were present in the reviewed project folder. Add tests for critical workflows before presenting the project as production-ready.

## Future improvements

- Move all credentials and environment-specific settings out of source-controlled configuration.
- Add automated tests for authentication, role permissions, leave approvals, attendance, and shift-conflict handling.
- Add deployment instructions and environment-specific profiles.
- Connect and document real email/SMS/push delivery providers.
- Add screenshots or a short demo recording with fictional employee data.
