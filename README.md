# mern-stack

A Node.js + Express + MongoDB backend for books and authentication, with JWT-based auth and CRUD APIs.

## Features

- User registration and login
- JWT authentication
- Book CRUD endpoints
- MongoDB integration with Mongoose
- Local and Atlas-ready configuration

## Project structure

- controllers/ - request handling and business logic
- routes/ - API route definitions
- models/ - MongoDB schemas
- middleware/ - authentication middleware
- server.js - entry point
- seed.js - sample data seeding

## Setup

1. Install dependencies
   ```bash
   npm install
   ```
2. Start the server
   ```bash
   npm start
   ```
3. Seed sample data once if needed
   ```bash
   npm run seed
   ```

## Environment

Create a local environment file with:

```env
MONGO_URL=mongodb://localhost:27017/bookdb
PORT=8800
JWT_SECRET=supersecretkey
```

## API overview

- POST /api/auth/register
- POST /api/auth/login
- GET /api/books
- POST /api/books
- PUT /api/books/:id
- DELETE /api/books/:id
