# TaskFlow

TaskFlow is a full-stack task management workspace with JWT authentication, owner-scoped CRUD operations, status filtering, search, due dates, and a responsive dashboard.

## Features

- User registration and login with bcrypt password hashing and JWT sessions
- Protected dashboard, task list, create, and edit routes
- Create, read, update, delete, and complete tasks
- Status and priority badges, due dates, dynamic dashboard counts
- Case-insensitive title and description search combined with status filters
- Loading, empty, validation, confirmation, error, and toast states
- Responsive sidebar navigation for mobile and desktop

## Stack

React, Vite, React Router, Axios, Lucide React, React Hot Toast, Express, MongoDB, Mongoose, JWT, bcryptjs, CORS, and dotenv.

## Structure

```text
taskflow/
  frontend/   React/Vite client
  backend/    Express/Mongoose API
```

## Setup

Install Node.js 18+ and MongoDB locally, or create a MongoDB Atlas cluster. Copy the supplied environment files and replace the example secrets as needed.

Backend variables in `backend/.env`:

```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/taskflow
JWT_SECRET=replace_with_a_long_random_secret
JWT_EXPIRE=7d
CLIENT_URL=http://localhost:5173
```

Frontend variable in `frontend/.env`:

```env
VITE_API_URL=http://localhost:5000/api
```

Install and run in separate terminals:

```bash
cd backend
npm install
npm run dev
```

```bash
cd frontend
npm install
npm run dev
```

Open the Vite URL shown in the terminal, normally `http://localhost:5173`.

## API

- `POST /api/auth/register`
- `POST /api/auth/login`
- `GET /api/tasks?status=Pending&search=react`
- `GET /api/tasks/:id`
- `POST /api/tasks`
- `PUT /api/tasks/:id`
- `PATCH /api/tasks/:id/complete`
- `DELETE /api/tasks/:id`
- `GET /api/health`

All task endpoints require `Authorization: Bearer <token>`.

## Testing

Use the UI to register, log in, create tasks, filter/search, edit, complete, delete, refresh, and log out. Verify that `/api/health` responds and that MongoDB is running. Build checks can be run with:

```bash
cd frontend && npm run build
cd backend && node -e "require('./server'); console.log('backend modules loaded')"
```

## Deployment

Deploy the backend to Render, Railway, Fly.io, or another Node host with `MONGO_URI`, `JWT_SECRET`, `JWT_EXPIRE`, `PORT`, and the deployed frontend origin in `CLIENT_URL`. Deploy the frontend to Vercel, Netlify, or static hosting with `VITE_API_URL` set to the deployed API `/api` URL. Configure SPA fallback rewrites so React Router routes resolve to `index.html`. Do not commit production secrets.

## Screenshots

Add deployment screenshots here when available.
