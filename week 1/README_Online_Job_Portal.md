# Online Job Portal and Recruitment Management System

## Project Overview

The Online Job Portal and Recruitment Management System is a simple application developed to connect job seekers and employers in one place. Job seekers can create an account, search for available jobs, apply for suitable positions, and check their application status. Employers can create an account, post job openings, and view applications received for their jobs.

This project is developed using Core Java, JDBC, and MySQL. It is designed as a beginner-level project to understand how a Java application works with a database.

## Problem Statement

Job seekers may find it difficult to search for suitable job opportunities and keep track of the applications they have submitted. Employers may also face difficulties managing job vacancies and applicant details manually.

This project aims to make these activities easier by maintaining job details, user information, and application status in a single system.

## Project Objectives

- Provide registration and login for job seekers and employers.
- Allow users to view and update their profile details.
- Allow job seekers to search for available job vacancies.
- Enable job seekers to apply for suitable jobs.
- Allow employers to post job openings.
- Help employers view applicants for their posted jobs.
- Allow employers to update application status.
- Help job seekers track the status of their applications.

## Main Features

| **Feature** | **What it does** |
| --- | --- |
| User Registration and Login | Allows job seekers and employers to create an account and sign in. |
| Profile Management | Allows users to view and update their profile information. |
| Job Search | Allows job seekers to search for available jobs using a keyword. |
| Job Application | Allows job seekers to apply for a job using its Job ID. |
| Resume Details | Allows job seekers to enter the location of their resume file when applying. |
| Job Posting | Allows employers to add job openings with company, location, and description details. |
| Applicant Management | Allows employers to view the applicants who applied for their jobs. |
| Application Tracking | Allows job seekers to check whether their application is pending, shortlisted, or rejected. |

## Tech Stack

| **Technology** | **Purpose** |
| --- | --- |
| Core Java | Implements the main application logic, menus, and operations. |
| JDBC | Connects the Java application with the MySQL database. |
| MySQL | Stores user, job, and application details. |
| SQL | Creates and manages the database tables and records. |
| Git | Tracks changes made to the project files. |
| GitHub | Hosts the project repository and supports sharing. |

## Project Structure

```text
Online-Job-Portal/
├── README.md
├── JobPortal.java
└── database.sql
```

## How to Run the Project

1. Install the Java Development Kit (JDK).
2. Install MySQL Server and open MySQL Workbench.
3. Run the SQL commands in `database.sql` to create the database and tables.
4. Download the MySQL Connector/J library.
5. Add the connector JAR file to the project classpath.
6. Update the MySQL username and password in `JobPortal.java`.
7. Compile and run the Java program.

### Windows command

```bash
javac -cp ".;mysql-connector-j.jar" JobPortal.java
java -cp ".;mysql-connector-j.jar" JobPortal
```

## Expected Outcome

The system provides a simple way for job seekers to search and apply for job opportunities and check their application status. Employers can post vacancies and manage the applications they receive. It helps reduce manual work and keeps job and application details organized in a MySQL database.

## Project Note

This version is a console-based Java application that demonstrates Core Java and JDBC database connectivity. The resume field stores the file path entered by the job seeker; it does not upload the resume to a web server. This project is created for learning and academic practice.

## Author

**[Your Name]**

BCA

**[Your College Name]**
