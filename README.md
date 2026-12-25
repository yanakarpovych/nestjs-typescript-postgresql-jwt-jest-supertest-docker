# NestJS Task Management API

A REST API for managing tasks, built with NestJS, TypeScript, PostgreSQL, and TypeORM.

## Tech Stack

- NestJS, TypeScript, Node.js
- PostgreSQL, TypeORM
- JWT, Passport, bcrypt
- Jest, Supertest
- Docker, Docker Compose

## Features

- User registration and JWT authentication.
- Role-based access control.
- Task CRUD operations.
- Task labels.
- Filtering, searching, sorting, and pagination.
- User-specific task access.
- Database migrations and automated tests.

## Getting Started

### Prerequisites

- Node.js and npm
- Docker Desktop

### Setup

```bash
git clone <your-repository-url>
cd nestjs-task-management-api
cp .env.example .env
```

Set a secure `JWT_SECRET` in `.env`, then start the application:

```bash
docker compose up -d --build
```

The API will be available at:

`http://localhost:3000`

Stop the application:

```bash
docker compose down
```

## Authentication

Register with `POST /auth/register`, then log in using `POST /auth/login`.

Use the returned JWT in the `Authorization` header:

```text
Authorization: Bearer <jwt-token>
```

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/auth/register` | Register |
| POST | `/auth/login` | Login |
| GET | `/auth/profile` | Get user profile |
| GET | `/auth/admin` | Admin-only endpoint |
| GET | `/tasks` | Get user's tasks |
| GET | `/tasks/:id` | Get a task |
| POST | `/tasks` | Create a task |
| PATCH | `/tasks/:id` | Update a task |
| DELETE | `/tasks/:id` | Delete a task |
| POST | `/tasks/:id/labels` | Add labels |
| DELETE | `/tasks/:id/labels` | Remove labels |

Task statuses: `OPEN`, `IN_PROGRESS`, `DONE`.

All task endpoints require authentication. Users can access only their own tasks.

## Testing

```bash
npm test -- --runInBand
npm run test:e2e -- --runInBand
```

End-to-end tests require a separate PostgreSQL database named `tasks_e2e`.