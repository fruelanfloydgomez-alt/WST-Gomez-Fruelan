# Week 01 - Hands-on Activity 1

## Student Information

- Student Name: Fruelan Floyd H. Gomez
- Course: BSIT - 3rd Year
- Section: [Your Section]
- Subject: Web Systems and Technologies
- Term: Prelim

## Activity Title

Development Environment, GitHub Repository and Web Architecture Diagram

## Activity Objectives

- Install and verify the required development tools.
- Create and organize a GitHub repository.
- Analyze an existing web application.
- Design a three-tier web architecture diagram.
- Perform basic Git operations.
- Prepare technical documentation.

## Installed Development Tools

| Software | Version |
|---|---|
| Visual Studio Code | 1.146.0 |
| Git | 2.55.0 |
| PHP | 8.2.12 |
| Composer | 2.10.2 |
| Node.js | 24.18.0 |
| NPM | 11.16.0 |
| Postman | 12.40.2 |

## Development Environment Verification

![Development Tools](screenshots/development-tools-verification.png)

## Postman Verification

![Postman Testing](screenshots/postman-verification.png)

## Existing Web Application Analysis

I selected Google Classroom because it is commonly used by students and teachers to manage learning activities. It allows users to access learning materials, submit assignments, and receive feedback.

[View Complete Web Application Analysis](web-application-analysis.md)

## Web Architecture Diagram

![Web Architecture Diagram](web-architecture-diagram.png)

## Architecture Explanation

The proposed Task Management Web Service follows a three-tier architecture.

### Presentation Layer

The presentation layer consists of the web browser and frontend application using HTML, CSS, and JavaScript. It allows users to view and manage their tasks.

### Application Layer

The application layer uses Laravel and REST API to process requests, validate information, and handle business logic.

### Data Layer

The data layer uses MySQL to store user information, tasks, and task status.

The frontend communicates with the backend through HTTP or HTTPS requests and receives JSON responses. The backend communicates with the database to store and retrieve information.

## Learning Reflection

### What did you learn from this laboratory activity?

I learned how to prepare and verify the development tools needed for web application development. I also learned how to create a GitHub repository, organize project files, test an API using Postman, and design a web architecture diagram.

### Why is proper web architecture important?

Proper web architecture is important because it makes an application more organized, secure, and easier to maintain. Separating the frontend, backend, and database helps developers understand and manage the responsibilities of each component.

### How can Git and GitHub help you in your future development projects?

Git and GitHub can help me track changes, manage my source code, and collaborate with other developers. They also allow me to review previous versions of my project and maintain an organized record of my development progress.
