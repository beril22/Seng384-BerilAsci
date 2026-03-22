# Person Management System (Full-Stack Docker App)

Project DescriptionThis application is a simple Person Management System that allows users to perform full CRUD operations. It is designed to demonstrate the full web development lifecycle, including frontend-backend integration, database persistence, and containerization.

# Technologies Used:

- Frontend: React Backend: Node.js (Express)
- Database: PostgreSQL
- Infrastructure: Docker & Docker Compose

# How to Run the ProjectTo start the entire system with a single command, ensure you have Docker installed and run the following in the project root:

docker compose up --build

- Frontend: Accessible at http://localhost:3000
- Backend API: Accessible at http://localhost:5000/api

# API Documentation

The following endpoints are implemented in the Node.js Express API:

Method | Endpoint | Description

GET | /api/people | Get all people

GET | /api/people/:id | Get single person

POST | /api/people | Create new person

PUT | /api/people/:id | Update person

DELETE | /api/people/:id | Delete person

# Features & Implementation

- Full CRUD: Create, Read, Update, and Delete operations are fully functional across the entire stack.
- Validation: Includes client-side (Regex) and server-side validation for email formats and required fields.
- Database Initialization: The PostgreSQL people table is created automatically using an SQL initialization script.
- Environment Configuration: Securely handles database credentials using environment variables.

# Screenshots

- Registration Form Page:
  ![alt text](image-1.png)  
  ![alt text](image-2.png)
  ![alt text](image-5.png)

- People List Page:
  ![alt text](image-4.png)

- CRUD Operations (Edit/Delete):
  ![alt text](image-6.png)
  ![alt text](image-7.png)

- Backend Page:
  ![alt text](image-8.png)
