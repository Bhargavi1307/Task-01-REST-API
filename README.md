# Task 01 - REST API

A simple RESTful API built with Node.js, Express, and MongoDB for managing 
user records — supporting full CRUD operations (Create, Read, Update, Delete).

## Tech Stack

- **Node.js** — runtime environment
- **Express 5** — web framework
- **MongoDB + Mongoose** — database and ODM
- **dotenv** — environment variable management
- **cors** — cross-origin resource sharing
- **nodemon** (dev) — auto-restart during development

## Project Structure

Task-01-REST-API/
├── config/           # Database connection setup
├── controllers/       # Request handling logic
├── middleware/         # Error handling middleware
├── models/             # Mongoose schemas
├── routes/             # API route definitions
├── server.js           # Entry point
├── .env                 # Environment variables (not committed)
└── .gitignore

## Getting Started

### Prerequisites
- Node.js installed
- A MongoDB database (local or MongoDB Atlas)

### Installation

1. Clone the repository

git clone https://github.com/Bhargavi1307/Task-01-REST-API.git
cd Task-01-REST-API

2. Install dependencies

npm install

3. Create a .env file in the root directory with:

PORT=5000
MONGODB_URI=your_mongodb_connection_string

4. Start the server

node server.js

Or with auto-restart during development:

npx nodemon server.js

The server will run at http://localhost:5000

## API Endpoints

Base URL: http://localhost:5000/api/users

| Method | Endpoint          | Description              |
|--------|-------------------|---------------------------|
| POST   | /api/users        | Create a new user          |
| GET    | /api/users        | Get all users               |
| GET    | /api/users/:id    | Get a single user by ID      |
| PUT    | /api/users/:id    | Update a user by ID          |
| DELETE | /api/users/:id    | Delete a user by ID          |

## Author

Bhargavi More
