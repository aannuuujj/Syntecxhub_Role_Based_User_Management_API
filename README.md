# Role-Based User Management API

A secure backend REST API that implements user authentication, authorization, and role-based access control (RBAC) using Node.js, Express.js, MongoDB Atlas, and JWT.

## Overview

This project demonstrates how modern applications manage user access through authentication and authorization mechanisms. It includes secure login and registration workflows, JWT-based authentication, and admin-only operations for user management.

## Features

* User Registration
* User Login
* Password Hashing with bcryptjs
* JWT Authentication
* Role-Based Access Control (Admin/User)
* Protected Routes
* Get All Users
* Block Users
* Promote Users to Admin
* MongoDB Atlas Integration

## Tech Stack

* Node.js
* Express.js
* MongoDB Atlas
* Mongoose
* JWT (JSON Web Token)
* bcryptjs
* dotenv

## API Endpoints

### Authentication

| Method | Endpoint | Description                        |
| ------ | -------- | ---------------------------------- |
| POST   | /signup  | Register a new user                |
| POST   | /login   | Authenticate user and generate JWT |

### Admin Operations

| Method | Endpoint     | Description                  |
| ------ | ------------ | ---------------------------- |
| GET    | /admin       | Access protected admin route |
| GET    | /users       | Retrieve all users           |
| PUT    | /block/:id   | Block a user                 |
| PUT    | /promote/:id | Promote user to admin        |

## Project Structure

```bash
middleware/
models/
server.js
package.json
```

## Learning Outcomes

Through this project, I gained practical experience with:

* Authentication & Authorization
* JWT Security
* Express Middleware
* MongoDB Integration
* REST API Development
* Role-Based Access Control

## Author

Anuj Suryawanshi
