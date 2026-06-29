# Todo REST API

A simple REST API for task management built with FastAPI and SQLite.

## 🛠️ Tech Stack

- **Python** + **FastAPI**
- **SQLite** + **SQLAlchemy**
- **Uvicorn** (ASGI server)

## 🚀 Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /tasks | Create a new task |
| GET | /tasks | Get all tasks |
| GET | /tasks/{id} | Get task by ID |
| PUT | /tasks/{id} | Update a task |
| DELETE | /tasks/{id} | Delete a task |

## ⚙️ Installation

```bash
git clone https://github.com/12Dmitry12-hub/todo-api.git
cd todo-api
python -m venv venv
source venv/bin/activate
pip install fastapi uvicorn sqlalchemy
uvicorn main:app --reload
```

API docs available at: `http://127.0.0.1:8000/docs`
