# Task Manager API

## Setup
1. Clone repo and run `npm install`
2. Create `.env` file with:
   - MONGO_URI
   - JWT_SECRET
   - PORT
3. Run `npm start`

## Deployment
Works on Railway, Render, or any Node hosting.

## Routes
- `POST /api/users/signup`
- `POST /api/users/login`
- `POST /api/tasks`
- `GET /api/tasks`
- `GET /api/tasks/:id`
- `PUT /api/tasks/:id`
- `DELETE /api/tasks/:id`
- `GET /health`
