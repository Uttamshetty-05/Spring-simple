# Employee Management REST API

## Project Overview

This is a simple Employee Management REST API built using Spring Boot. The project demonstrates CRUD (Create, Read, Update, Delete) operations using REST endpoints.

## Features

* Get all employees
* Get employee by ID
* Add a new employee
* Update employee details
* Delete employee

## Technologies Used

* Java 17
* Spring Boot
* Maven
* REST API
* JSON

## API Endpoints

### Get All Employees

GET /employees

### Get Employee By ID

GET /employees/{id}

Example:

GET /employees/1

### Add Employee

POST /employees

Request Body:

{
"id": 4,
"name": "Kiran",
"salary": 80000
}

### Update Employee

PUT /employees/{id}

Example:

PUT /employees/1

Request Body:

{
"name": "Uttam Shetty",
"salary": 90000
}

### Delete Employee

DELETE /employees/{id}

Example:

DELETE /employees/2

## Project Structure

src/main/java

* EmployeeManagementApplication.java
* Employee.java
* EmployeeController.java

## How to Run

1. Clone the repository
2. Open the project in VS Code or IntelliJ IDEA
3. Run:

mvn spring-boot:run

4. Access the API at:

http://localhost:8080/employees

## Future Enhancements

* MySQL Integration
* Spring Data JPA
* Hibernate
* Service Layer
* Exception Handling
* Swagger Documentation
* Validation

## Author

Uttam Shetty
