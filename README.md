# Customer Management Application

## Overview
Customer Management Application is a web-based application developed using ASP.NET Core MVC architecture. The application allows users to manage customer records efficiently with complete CRUD (Create, Read, Update, Delete) functionality.

The application includes secure authentication and authorization features using ASP.NET Core Identity Framework.

---

## Technologies Used

- ASP.NET Core MVC
- C#
- Entity Framework Core
- Code First Approach
- SQL Server
- ASP.NET Core Identity Framework
- Bootstrap
- Dependency Injection

---

## Features

### Authentication & Security
- User Registration
- User Login
- Forgot Password Functionality
- Logout Functionality
- Identity Framework Integration

### Customer Management
- Add Customer
- Update Customer
- Delete Customer
- View Customer Details
- List All Customers

### Technical Features
- Code First Database Design
- Entity Framework Core Migrations
- Single Database Architecture
- Dependency Injection Implementation
- Responsive UI using Bootstrap

---

## Architecture

The application follows the MVC (Model-View-Controller) design pattern:

- **Model** → Handles data and business logic
- **View** → User Interface
- **Controller** → Handles user requests and application flow

Dependency Injection is used to make the application loosely coupled and maintainable. This helps if the data source changes in the future.

---

## Database

- SQL Server is used as the primary database.
- The application currently uses a single database architecture.
- Entity Framework Core migrations are used for database version control and updates.

---

## Installation Steps

### Prerequisites
- Visual Studio 2022 or later
- .NET SDK
- SQL Server

---

### Clone Repository

```bash
git clone <repository-url>
