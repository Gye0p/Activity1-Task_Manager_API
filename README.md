# Task Manager API

A REST API built with **Symfony** and **API Platform** to manage tasks.

## Requirements

- PHP 8.2+
- Composer
- Docker & Docker Compose
- Symfony CLI (optional, for local development)

## Project Setup

### 1. Clone the Repository

```bash
git clone <your-repo-url>
cd task-manager-api
```

### 2. Install Dependencies

```bash
composer install
```

### 3. Start Docker Containers

```bash
docker compose up -d
```

This starts:
- **MySQL** database (`task_manager_api`) on port `3307`
- **phpMyAdmin** on http://localhost:8080

### 4. Run Database Migrations

```bash
php bin/console doctrine:migrations:migrate
```

### 5. Start the Symfony Server

```bash
symfony serve
```

The API will be available at: **http://127.0.0.1:8000**

## API Documentation

Access the interactive API documentation at:

**http://127.0.0.1:8000/api**

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/tasks` | List all tasks |
| POST | `/api/tasks` | Create a new task |
| GET | `/api/tasks/{id}` | Get a specific task |
| PUT | `/api/tasks/{id}` | Replace a task |
| PATCH | `/api/tasks/{id}` | Update a task partially |
| DELETE | `/api/tasks/{id}` | Delete a task |

## Task Entity Fields

| Field | Type | Description |
|-------|------|-------------|
| `id` | integer | Auto-generated ID (read-only) |
| `title` | string | Task title (required) |
| `description` | text | Task description (optional) |
| `isCompleted` | boolean | Completion status (default: false) |
| `createdAt` | datetime | Creation timestamp (read-only, auto-set) |

## Example API Usage

### Create a Task (POST)

```bash
curl -X POST http://127.0.0.1:8000/api/tasks \
  -H "Content-Type: application/json" \
  -d '{"title": "Buy groceries", "description": "Milk, eggs, bread"}'
```

### Get All Tasks (GET)

```bash
curl http://127.0.0.1:8000/api/tasks
```

### Mark Task as Completed (PATCH)

```bash
curl -X PATCH http://127.0.0.1:8000/api/tasks/1 \
  -H "Content-Type: application/merge-patch+json" \
  -d '{"isCompleted": true}'
```

### Delete a Task (DELETE)

```bash
curl -X DELETE http://127.0.0.1:8000/api/tasks/1
```

## Docker Services

| Service | Container Name | Port |
|---------|----------------|------|
| MySQL 8.0 | task_manager_mysql | 3307 |
| phpMyAdmin | task_manager_phpmyadmin | 8080 |

## Database Configuration

- **Database name:** `task_manager_api`
- **Username:** `app`
- **Password:** `password`
