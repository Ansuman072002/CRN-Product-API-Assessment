# CRN Product API Assessment

## Overview

This project is a RESTful Web API developed using ASP.NET Core Web API (.NET 8) for managing Products and Items. The application follows Clean Architecture principles with Repository Pattern, Service Layer, JWT Authentication, Validation, Logging, and Unit Testing.

---

## Tech Stack

* .NET 8
* ASP.NET Core Web API
* SQL Server
* Entity Framework Core
* JWT Authentication
* Swagger / OpenAPI
* FluentValidation
* Serilog Logging
* xUnit
* Moq
* Docker

---

## Project Structure

Solution

* API

  * Controllers
  * Middleware
  * Extensions

* Application

  * DTOs
  * Interfaces
  * Services
  * Validators

* Domain

  * Entities
  * Exceptions

* Infrastructure

  * Data
  * Repositories

* Tests

  * API.Tests
  * Application.Tests

---

## Database Tables

### Product

| Column      | Type          |
| ----------- | ------------- |
| Id          | INT           |
| ProductName | NVARCHAR(255) |
| CreatedBy   | NVARCHAR(100) |
| CreatedOn   | DATETIME      |
| ModifiedBy  | NVARCHAR(100) |
| ModifiedOn  | DATETIME      |

### Item

| Column    | Type |
| --------- | ---- |
| Id        | INT  |
| ProductId | INT  |
| Quantity  | INT  |

---

## Features

* Product CRUD Operations
* SQL Server Integration
* Entity Framework Core
* Repository Pattern
* Service Layer
* JWT Authentication
* Swagger Documentation
* FluentValidation
* Global Exception Handling
* Structured Logging
* Unit Testing with xUnit and Moq

---

## API Endpoints

### Authentication

POST /api/auth/login

### Products

GET /api/products

GET /api/products/{id}

POST /api/products

PUT /api/products/{id}

DELETE /api/products/{id}

---

## Setup Instructions

### Clone Repository

git clone https://github.com/Ansuman072002/CRN-Product-API-Assessment.git

### Update Database

Run Migration:

Update-Database

### Run Application

dotnet run

### Open Swagger

[https://localhost:{port}/swagger](https://localhost:{port}/swagger)

---

## Test Credentials

Username: admin

Password: Admin@123

---

## Testing

Run Unit Tests:

dotnet test

---

## Author

Ansuman Muduli

.NET Full Stack Developer
