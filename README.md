# Spring Boot REST API – Employee Management

## Overview

This project is a RESTful web application developed using **Spring Boot** to manage employee information through HTTP requests.

It provides CRUD (Create, Read, Update, Delete) operations and uses Spring Data JPA for database interaction.

## Technologies Used

- Java
- Spring Boot
- Spring Data JPA
- Spring Web
- Maven
- H2 Database
- NetBeans
- Postman

## Features

- Create a new employee.
- Retrieve all employees.
- Retrieve an employee by ID.
- Update employee information.
- Delete an employee.
- Handle resource-not-found exceptions.
- Return appropriate HTTP status codes.

## API Endpoints

Base URL: `http://localhost:8081/api/v1/employees`

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/v1/employees` | Create an employee |
| GET | `/api/v1/employees` | Retrieve all employees |
| GET | `/api/v1/employees/{id}` | Retrieve an employee by ID |
| PUT | `/api/v1/employees/{id}` | Update an employee |
| DELETE | `/api/v1/employees/{id}` | Delete an employee |

## Employee Data Structure

```json
{
  "firstName": "Ameni",
  "lastName": "Rattouli",
  "emailId": "ameni@example.com"
}
```

## How to Run the Project

1. Clone the repository:

```bash
git clone https://github.com/Ameni-Rattouli/Spring-Boot-Rest-ws.git
```

2. Open the project in NetBeans or another Java IDE.

3. Run the Spring Boot application.

4. The API will be available at:

```text
http://localhost:8081
```

## Testing

The REST API endpoints were tested using **Postman** to verify the CRUD operations and HTTP responses.


**Ameni Rattouli**

GitHub: [Ameni-Rattouli](https://github.com/Ameni-Rattouli)
