Scalable Web App with Authentication & Dashboard

This repository contains a full-stack web application built as part of the Frontend Developer Intern Assignment.
The project demonstrates frontend engineering skills, secure authentication, backend API integration, and a scalable architecture.

🚀 Tech Stack
Frontend

React.js / Next.js

Tailwind CSS

Axios

JWT Authentication

Responsive UI

Backend

Node.js + Express (or FastAPI)

MongoDB

JWT Authentication

bcrypt (password hashing)

✨ Features
🔐 Authentication

User Signup & Login

JWT-based authentication

Protected dashboard routes

Logout functionality

👤 User Profile

Fetch logged-in user profile

Update user details

📋 Dashboard (CRUD – Tasks)

Create, Read, Update, Delete tasks

Search & filter functionality

🛡️ Security

Hashed passwords using bcrypt

JWT token validation middleware

Server & client-side validation

Centralized error handling

📁 Project Structure
.
├── frontend/
│   ├── components/
│   ├── pages/ or app/
│   ├── services/
│   ├── styles/
│   └── utils/
│
├── backend/
│   ├── controllers/
│   ├── routes/
│   ├── models/
│   ├── middleware/
│   ├── config/
│   └── server.js
│
└── README.md

⚙️ Environment Variables
Backend (.env)
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret

Frontend (.env.local)
NEXT_PUBLIC_API_BASE_URL=http://localhost:5000/api

▶️ Run Locally
1️⃣ Clone Repository
git clone https://github.com/your-username/frontend-developer-intern-task.git
cd frontend-developer-intern-task

2️⃣ Start Backend
cd backend
npm install
npm run dev

3️⃣ Start Frontend
cd frontend
npm install
npm run dev


Frontend: http://localhost:3000

Backend: http://localhost:5000

🔌 API Endpoints
Auth

POST /api/auth/register – Register user

POST /api/auth/login – Login user

Profile

GET /api/user/profile – Fetch profile

PUT /api/user/profile – Update profile

Tasks

GET /api/tasks – Get all tasks

POST /api/tasks – Create task

PUT /api/tasks/:id – Update task

DELETE /api/tasks/:id – Delete task

📎 Postman collection included

📈 Scalability Notes

Modular frontend components

Centralized API service layer

Backend structured for easy scaling

Ready for deployment on Vercel / Render

Easily extendable to microservices architecture

✅ Assignment Checklist

 Responsive UI

 Authentication with JWT

 Protected Dashboard

 CRUD Operations

 Secure password hashing

 Clean & scalable code
