# Role-Based User Management API

A secure backend REST API implementing authentication, authorization, and Role-Based Access Control (RBAC) using Node.js, Express.js, MongoDB Atlas, JWT, and bcryptjs.

## Overview

This project demonstrates how modern applications manage user access through secure authentication and authorization mechanisms. It includes user registration, login functionality, JWT-based authentication, protected routes, and admin-only operations for managing users.

## Features

* User Registration
* User Login
* Password Hashing using bcryptjs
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

## Installation

```bash
git clone https://github.com/aannuuujj/Syntecxhub_Role_Based_User_Management_API.git

cd Syntecxhub_Role_Based_User_Management_API

npm install

npm start
```

## Environment Variables

Create a `.env` file in the root directory and add:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
PORT=5000
```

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
* Backend Application Security

## Author

**Anuj Suryawanshi**

Software Developer focused on backend systems, authentication workflows, and modern web applications.
