# Task API

A small CRUD API for managing a to-do list, built with **FastAPI**. Tasks are stored **in-memory** (no database) — data resets whenever the server restarts.

## What this is

A REST API supporting the four CRUD operations on a list of tasks: create, read, update, and delete. Built as part of the FlyRank Backend Internship, Week 2.

## How to run it

**Requirements:** Python 3.10+, `fastapi`, `uvicorn`

```bash
pip install fastapi uvicorn
uvicorn main:app --reload --port 8000
```

The server will start at `http://localhost:8000`.

Interactive API docs (Swagger UI) are available at `http://localhost:8000/docs`.

## Endpoints

| Method | Path             | Description                       | Success | Errors        |
|--------|------------------|------------------------------------|---------|----------------|
| GET    | `/`              | API info                          | 200     | —              |
| GET    | `/health`        | Health check                      | 200     | —              |
| GET    | `/tasks`         | List all tasks                    | 200     | —              |
| GET    | `/tasks/{id}`    | Get a single task by id           | 200     | 404            |
| POST   | `/tasks`         | Create a new task                 | 201     | 400            |
| PUT    | `/tasks/{id}`    | Update a task's title/done status | 200     | 400, 404       |
| DELETE | `/tasks/{id}`    | Delete a task                     | 204     | 404            |

## Example request

```
curl -i http://localhost:8000/tasks/1
```

```
HTTP/1.1 200 OK
date: Thu, 30 Jul 2026 09:31:56 GMT
server: uvicorn
content-length: 39
content-type: application/json

{"id":1,"title":"Buy milk","done":true}
```

## Swagger UI

![Swagger UI showing all endpoints](swagger-screenshot.png)

## Notes

- Data is stored in memory only — restarting the server resets tasks back to the 3 seeded examples.
- `title` is required and cannot be empty for `POST` and `PUT` requests; invalid input returns `400` with a JSON error message.
- Requesting an unknown task id returns `404` with a JSON error message.
