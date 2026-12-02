# Employee Management System (EMS) – Backend

A backend application built using Java and Spring Boot to manage employee records through RESTful APIs. It provides CRUD (Create, Read, Update, Delete) operations with MySQL database integration and Hibernate/JPA for data persistence.

## Tech Stack

- **Language:** Java
- **Framework:** Spring Boot
- **ORM:** Hibernate / Spring Data JPA
- **Database:** MySQL
- **API Testing:** Postman
- **Architecture:** Controller-Service-Repository

## Features

- Create new employee records
- Retrieve employee details
- Update existing employee information
- Delete employee records
- RESTful API endpoints for employee management
- Layered backend architecture
- MySQL database integration
- API testing using Postman

## Project Architecture

The application follows a layered architecture:

- **Controller Layer:** Handles incoming HTTP requests and API responses.
- **Service Layer:** Contains the business logic.
- **Repository Layer:** Handles database operations using Spring Data JPA.
- **Database Layer:** Stores employee records in MySQL.

## How to Run the Project

1. Clone the repository:

   ```bash
   git clone [YOUR_REPOSITORY_URL](https://github.com/pratiksha-bawaskar/Employee_Management_System)
   ```

2. Open the project in IntelliJ IDEA or Eclipse.

3. Configure your MySQL database credentials in `application.properties`.

4. Ensure MySQL is running.

5. Run the Spring Boot application.

6. Test the REST API endpoints using Postman.

## Database Configuration

Configure the following properties in `application.properties` according to your local MySQL setup:

- Database URL
- Database username
- Database password
- JPA/Hibernate configuration

**Note:** Do not commit actual database passwords or sensitive credentials to GitHub.

## API Testing

The REST API endpoints can be tested using Postman to verify employee creation, retrieval, updating, and deletion operations.

## Author

**Pratiksha Bawaskar**

Java Backend Developer

