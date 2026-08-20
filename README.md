# Tasky

A FastAPI-based task management REST API with JWT authentication powered by Supabase and PostgreSQL.

## Project Overview

Tasky is a lightweight, production-ready task management service built with FastAPI. It provides a complete CRUD API for managing tasks while enforcing JWT-based authentication via Supabase Auth. The application uses PostgreSQL for task persistence and includes health checks, public endpoints, and protected routes out of the box.

## Environment Setup

Create a `.env` file in the project root with the following variables:

| Variable | Description |
|----------|-------------|
| `POSTGRES_USER` | PostgreSQL username |
| `POSTGRES_PASSWORD` | PostgreSQL password |
| `POSTGRES_DB` | PostgreSQL database name |
| `SUPABASE_URL` | Supabase project URL |
| `SUPABASE_KEY` | Supabase anon/public key |

## Getting Started

Launch the application and its PostgreSQL dependency with Docker:

```bash
docker-compose up --build
```

The API will be available at `http://localhost:8000`.

## API Reference

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/` | API root with version and endpoint list | No |
| GET | `/health` | Health check endpoint | No |
| GET | `/public/info` | Public welcome information | No |
| POST | `/auth/signup` | Register a new user | No |
| POST | `/auth/login` | Authenticate and receive access tokens | No |
| POST | `/auth/logout` | Revoke the current session | Yes |
| GET | `/protected/profile` | Retrieve the authenticated user's profile | Yes |
| GET | `/tasks` | Retrieve all tasks | Yes |
| GET | `/tasks/{id}` | Retrieve a single task by ID | Yes |
| POST | `/tasks` | Create a new task | Yes |
| PUT | `/tasks/{id}` | Update an existing task | Yes |
| DELETE | `/tasks/{id}` | Delete a task | Yes |

## API Documentation

Interactive Swagger UI documentation is available once the application is running at `/docs`.

![Swagger UI](screenshots/swagger_with_authorize_button.png)


## AI VS ME

#### My Prompt
Create a new directory named "ai-vs-me" containing a `main.py` file. This file should implement a FastAPI application that includes the same tasks endpoints found in the existing root `main.py`, but without making any explicit references to the original file.

Implement the following authentication system using Supabase as the identity provider:

1. Authentication Endpoints:
- POST /signup: Returns 201 on success; returns 400 if the email or password is missing.
- POST /login: Returns 200 on success; returns 400 if email or password is missing; returns 401 if Supabase returns invalid credentials.
- POST /logout: Returns 204 on success.

2. Middleware and Security:
- Implement a middleware to validate the Bearer token in the request header.
- The middleware must return a 401 Unauthorized status if the token is missing or invalid.
- Ensure the middleware does not block access to the following routes: /signup, /login, /docs, and /public/info.
- Configure the Swagger UI (OpenAPI) to include the "Authorize" button and support Bearer token authentication.

3. Additional Endpoints:
- GET /public/info: A public, unprotected endpoint that returns the JSON response: `{"message": "Welcome stranger! This info is public."}`.
- GET /protected/profile: A protected endpoint that requires a valid token and returns the `id`, `email`, and `created_at` of the authenticated user.



#### Differences
- The AI generated code does not run at first trial
- Without specifying explicitly to place the middleware in a separate folder, it placed the middleware in the main.py file
- One major thing, since the "ai-vs-me" folder still lives within the main project's folder, the AI agent still drew context and copied a lot of things from my existing code, like errro messages in the middleware when the token is not present.
