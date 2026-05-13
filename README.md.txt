Project Overview

This project is a RESTful Blog API built using Node.js and Express.js. It provides backend functionality for a blogging platform, including:

CRUD operations for blog posts
User authentication using JWT
Middleware for logging, validation, and error handling
Clean layered architecture (routes, controllers, middleware)
Environment-based configuration
API-ready structure for frontend or mobile integration

The goal of this project is to demonstrate backend development best practices, including modular code structure, secure authentication, and scalable API design.

🧱 Tech Stack
Backend Runtime: Node.js
Framework: Express.js
Authentication: JSON Web Token (JWT)
Environment Management: dotenv
API Testing: Postman
Development Tools: nodemon
📁 Project Structure
blog-api/
│
├── server.js
├── package.json
├── .env.example
│
├── src/
│   ├── app.js
│   ├── controllers/
│   │   └── postController.js
│   ├── routes/
│   │   └── postRoutes.js
│   ├── middleware/
│   │   ├── authMiddleware.js
│   │   ├── errorHandler.js
│   │   └── requestLogger.js
│   ├── utils/
│   │   └── generateToken.js
│   └── config/
│       └── db.js
│
└── postman-collection.json
⚙️ Setup Instructions
1️⃣ Clone the repository
git clone https://github.com/your-username/blog-api.git
cd blog-api
2️⃣ Install dependencies
npm install
3️⃣ Create environment file

Create a .env file using .env.example:

PORT=3000
JWT_SECRET=your_secret_key
NODE_ENV=development
4️⃣ Run the server
Development mode:
npm run dev
Production mode:
npm start
5️⃣ Server will run on:
http://localhost:3000
📡 API Endpoints
🔍 Health Check
GET /api/health

Response:

{
  "status": "OK",
  "timestamp": "2026-05-13T10:00:00.000Z"
}
📝 Blog Posts API
1. Get all posts
GET /api/posts
Response:
[
  {
    "id": 1,
    "title": "First Post",
    "content": "Hello World"
  }
]
2. Get post by ID
GET /api/posts/:id
Response:
{
  "id": 1,
  "title": "First Post",
  "content": "Hello World"
}
3. Create a post
POST /api/posts
Request Body:
{
  "title": "New Post",
  "content": "This is my blog post"
}
Response:
{
  "message": "Post created successfully",
  "data": {
    "id": 123456,
    "title": "New Post",
    "content": "This is my blog post",
    "createdAt": "2026-05-13T10:10:00.000Z"
  }
}
4. Update a post
PUT /api/posts/:id
5. Delete a post
DELETE /api/posts/:id
🔐 Authentication

This API uses JWT-based authentication.

How it works:
User logs in (future enhancement)
Server generates JWT token
Token is sent in request header:
Authorization: Bearer <token>
Middleware verifies token before allowing access
🧩 Middleware Explanation
1. Request Logger Middleware
Logs every API request
Tracks method, URL, timestamp
2. Authentication Middleware
Validates JWT token
Protects secure routes
Attaches user data to request object
3. Error Handling Middleware
Centralized error handler
Returns consistent error response format
Prevents server crashes
📊 Response Format Standard

All API responses follow this structure:

Success Response:
{
  "success": true,
  "data": {},
  "message": ""
}
Error Response:
{
  "success": false,
  "statusCode": 400,
  "message": "Error message here"
}
🧪 Testing Guide (Postman)
Steps:
Open Postman
Import postman-collection.json
Run requests:
GET /api/posts
POST /api/posts
PUT /api/posts/:id
DELETE /api/posts/:id
🧠 Key Concepts Implemented
✔ Node.js Concepts
Event-driven architecture
Asynchronous request handling
Modular system (CommonJS)
✔ Express.js Concepts
Routing system
Middleware pipeline
Request/response lifecycle
✔ REST API Principles
Stateless communication
Proper HTTP methods
Standard status codes
✔ Security
JWT authentication
Protected routes
Token verification middleware
🧱 Architecture Overview
Client → Routes → Middleware → Controllers → Response

Flow:

Request enters route
Middleware processes request (auth/logging)
Controller executes business logic
Response sent back to client
🚀 Deployment

You can deploy this API on:

Render
Free Node.js hosting
Auto-deploy from GitHub
Railway
Simple backend deployment
Environment variable support
📌 Future Improvements
Add MongoDB database (Mongoose)
Add user registration & login system
Add Swagger API documentation
Add unit testing (Jest)
Add pagination for posts