
# JobMatch

### Full-Stack Cross-Platform Service Marketplace

![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square)
![.NET 8](https://img.shields.io/badge/.NET_8-512BD4?style=flat-square)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-512BD4?style=flat-square)
![.NET MAUI](https://img.shields.io/badge/.NET_MAUI-512BD4?style=flat-square)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square)
![Entity Framework Core](https://img.shields.io/badge/Entity_Framework_Core-512BD4?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Android%20%7C%20Windows-green?style=flat-square)
![Status](https://img.shields.io/badge/Status-Completed-success?style=flat-square)

## Overview

JobMatch is a full-stack cross-platform application designed
to connect clients with local service providers.

The platform allows users to search for professionals,
publish job opportunities, apply for available jobs,
communicate through an integrated messaging system and
share reviews.

A key feature is its dual-role account system, allowing
users to switch between client and service provider
profiles without creating separate accounts.

The project was independently designed and developed as
the final project for my Higher Technician qualification
in Multiplatform Application Development, completed in
June 2025.

## Application Screenshots

The following screenshots show the original application
running during the development and testing phase.

### Authentication and Registration

<p align="center">
  <img src="screenshots/login.png" width="220" alt="Login screen">
  &nbsp;&nbsp;
  <img src="screenshots/account-role.png" width="220" alt="Account role selection">
</p>

### Service Search and Job Management

<p align="center">
  <img src="screenshots/service-search.png" width="220" alt="Service search">
  &nbsp;&nbsp;
  <img src="screenshots/job-management.png" width="220" alt="Job management">
</p>

### Job Creation and Reviews

<p align="center">
  <img src="screenshots/create-job.png" width="220" alt="Create job">
  &nbsp;&nbsp;
  <img src="screenshots/rating.png" width="220" alt="User reviews">
</p>

The original application interface was developed in Spanish.

## Key Features

### Client Features

- Search for service providers by location and service.
- Create, edit and manage job postings.
- Review applications from service providers.
- Contact professionals through integrated messaging.
- Manage personal profiles.
- Submit ratings and reviews.

### Service Provider Features

- Create and manage professional profiles.
- Specify services and areas of expertise.
- Search for available job opportunities.
- Apply for open job postings.
- Communicate directly with clients.
- Receive and submit ratings and reviews.

### Shared Features

- User registration and authentication.
- Dynamic switching between client and provider roles.
- Form validation and user feedback.
- Integrated messaging.
- Cross-platform support for Android and Windows.

## Software Architecture

JobMatch follows a layered backend architecture,
separating API controllers, business logic and data access,
with an independent cross-platform client application.

```mermaid
flowchart TD
    A["Client Application - .NET MAUI / XAML"]
    B["REST API - ASP.NET Core / .NET 8"]
    C["Business Logic - Services Layer"]
    D["Data Access - Entity Framework Core"]
    E[("SQL Server Database")]

    A -->|HTTP / JSON| B
    B --> C
    C --> D
    D --> E
```

### Solution Structure

| Project | Responsibility |
| --- | --- |
| Job_Match.API | REST API and HTTP endpoints |
| Job_Match.Services | Business logic and application services |
| Job_Match.Data | Database entities and data persistence |
| Job_Match.Maui | Cross-platform client application |

## Technology Stack

| Area | Technologies |
| --- | --- |
| Programming Language | C# |
| Framework | .NET 8 |
| Frontend | .NET MAUI, XAML |
| Backend | ASP.NET Core Web API |
| Database | SQL Server Express 2019 |
| ORM | Entity Framework Core |
| Authentication | JWT, PasswordHasher |
| Communication | HttpClient, REST APIs, JSON |
| API Documentation | Swagger / OpenAPI |
| API Testing | Postman |
| Database Management | SQL Server Management Studio |
| Version Control | Git, GitHub |
| IDE | Visual Studio 2022 |

## Technical Highlights

### Backend Development

- RESTful API development.
- Separation of business logic and data access.
- HTTP request handling.
- JSON serialisation and deserialisation.
- Application-level validation.

### Database Design

- Relational database modelling.
- Entity-relationship diagrams.
- Database normalisation.
- Primary and foreign key relationships.
- Referential integrity.
- Indexes for frequently accessed fields.
- GUID-based identifiers.
- Entity Framework Core integration.

### Authentication and Security

- JWT-based authentication.
- Password hashing using PasswordHasher.
- Client and service provider role management.
- Input validation.

### Cross-Platform Development

- Android and Windows client application.
- XAML-based user interfaces.
- HTTP communication with the backend.
- Dynamic forms and field validation.
- User-friendly navigation.

## Software Development Lifecycle

The project covered the complete development lifecycle:

1. Market research and feasibility analysis.
2. Functional and non-functional requirements.
3. Use case modelling.
4. Database design and normalisation.
5. UML class and sequence diagrams.
6. User interface and user experience design.
7. Backend and frontend implementation.
8. Functional and API testing.
9. Application deployment.
10. Technical documentation and user manuals.

## Testing

The application was tested during development using:

- Swagger for API endpoint validation.
- Postman for HTTP request and response testing.
- Functional testing of application workflows.
- Form validation and error handling scenarios.
- Application testing on Android and Windows environments.

## Project Status

Completed academic portfolio project.

The application was originally connected to a cloud-hosted
backend API. The original cloud infrastructure has since
been decommissioned, and a live demo is currently unavailable.

The source code and original application screenshots remain
available for technical review.

Running the application would require restoring or
reconfiguring the backend infrastructure and database.

## Author

**Valentina Barceló**

Software Developer based in Dublin, Ireland.

Professional interests include software engineering,
backend development, artificial intelligence,
process automation and continuous learning.

- LinkedIn: [Valentina Barceló](https://www.linkedin.com/in/valentina-barcelo-7445252a5/)
- GitHub: [BarceloVal](https://github.com/BarceloVal)

---

*Curiosity to explore. Courage to grow.*
