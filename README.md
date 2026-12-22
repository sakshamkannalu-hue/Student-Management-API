# Student Management REST API

A RESTful API built using **Node.js, Express.js, and MySQL** to manage student records.

## Features
- Register a new student
- Retrieve all students
- Retrieve a student by ID
- Update student details
- Delete a student
- MySQL database connectivity
- REST API testing using Postman

## Technologies Used
- Node.js
- Express.js
- MySQL
- MySQL2
- dotenv
- CORS
- Postman

## Project Structure
```text
Student-Management-API/
├── config/
│   └── db.js
├── controllers/
│   └── studentController.js
├── routes/
│   └── studentRoutes.js
├── .gitignore
├── package.json
├── package-lock.json
└── server.js
```

## Installation and Setup

1. Clone the repository:
```bash
git clone https://github.com/sakshamkannalu-hue/Student-Management-API.git
```

2. Open the project folder:
```bash
cd Student-Management-API
```

3. Install dependencies:
```bash
npm install
```

4. Create a `.env` file in the root folder:
```env
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=student_management
PORT=5000
```

Replace `your_mysql_password` with your local MySQL password.

5. Start the server:
```bash
node server.js
```

Server runs at `http://localhost:5000`.

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/students` | Register a student |
| GET | `/api/students` | Get all students |
| GET | `/api/students/:id` | Get student by ID |
| PUT | `/api/students/:id` | Update student |
| DELETE | `/api/students/:id` | Delete student |

## Testing
All CRUD endpoints were tested successfully using Postman.

## Author
**Saksham Kannalu**

GitHub: https://github.com/sakshamkannalu-hue
