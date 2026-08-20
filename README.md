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

Interactive Swagger UI documentation is available once the application is running.

![Swagger UI](screenshots/swagger_with_authorize_button.png)
