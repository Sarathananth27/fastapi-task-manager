# TaskFlow — Task Manager Web Application

A production-ready full-stack task management app built with **FastAPI**, **SQLAlchemy**, and **vanilla JavaScript**. Features JWT authentication, per-user task isolation, filtering, pagination, and a sleek dark-mode UI.

---

## Tech Stack

| Layer      | Technology                              |
|------------|-----------------------------------------|
| Backend    | FastAPI, SQLAlchemy, SQLite/PostgreSQL  |
| Auth       | JWT (python-jose), bcrypt (passlib)     |
| Validation | Pydantic v2                             |
| Frontend   | HTML + CSS + Vanilla JS (no framework) |
| Testing    | pytest, httpx, TestClient               |
| Container  | Docker, docker-compose                  |

---

## Project Structure

```
taskmanager/
├── app/
│   ├── main.py              # FastAPI app, CORS, router mounts
│   ├── database.py          # SQLAlchemy engine + session
│   ├── models.py            # ORM models (User, Task)
│   ├── schemas.py           # Pydantic request/response schemas
│   ├── dependencies.py      # JWT auth dependency
│   ├── core/
│   │   ├── config.py        # Settings via pydantic-settings
│   │   └── security.py      # bcrypt hashing + JWT utilities
│   └── routes/
│       ├── auth.py          # POST /auth/register, /auth/login
│       └── tasks.py         # CRUD /tasks/
├── frontend/
│   └── index.html           # Single-page app (login, register, dashboard)
├── tests/
│   ├── conftest.py
│   └── test_main.py         # Full test suite (15+ tests)
├── .env.example
├── Dockerfile
├── docker-compose.yml
├── pytest.ini
├── requirements.txt
└── README.md
```

---

## Setup — Local Development

### 1. Clone & create virtual environment

```bash
git clone https://github.com/yourname/taskmanager.git
cd taskmanager
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure environment

```bash
cp .env.example .env
# Edit .env — at minimum change SECRET_KEY
```

### 4. Run the server

```bash
uvicorn app.main:app --reload
```

The API is now live at **http://localhost:8000**  
Interactive docs: **http://localhost:8000/docs**  
Frontend UI: **http://localhost:8000/**

---

## Environment Variables

| Variable                    | Default                        | Description                                |
|-----------------------------|--------------------------------|--------------------------------------------|
| `APP_NAME`                  | `Task Manager API`             | Display name                               |
| `DEBUG`                     | `false`                        | Enable debug mode                          |
| `DATABASE_URL`              | `sqlite:///./taskmanager.db`   | DB connection string                       |
| `SECRET_KEY`                | *(required)*                   | JWT signing secret — **change this!**      |
| `ALGORITHM`                 | `HS256`                        | JWT algorithm                              |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | `30`                         | Token lifetime in minutes                  |
| `ALLOWED_ORIGINS`           | `http://localhost:3000,...`    | Comma-separated CORS origins               |

**Generate a secure secret key:**
```bash
openssl rand -hex 32
```

---

## API Endpoints

### Authentication

| Method | Endpoint         | Description              | Auth required |
|--------|-----------------|--------------------------|---------------|
| POST   | `/auth/register` | Create new account       | No            |
| POST   | `/auth/login`    | Get JWT token            | No            |

**Register request body:**
```json
{ "email": "you@example.com", "password": "yourpassword" }
```

**Login response:**
```json
{ "access_token": "eyJ...", "token_type": "bearer" }
```

### Tasks

All task endpoints require `Authorization: Bearer <token>` header.

| Method | Endpoint          | Description                          |
|--------|-------------------|--------------------------------------|
| POST   | `/tasks/`         | Create a task                        |
| GET    | `/tasks/`         | List tasks (with filtering & paging) |
| GET    | `/tasks/{id}`     | Get single task                      |
| PUT    | `/tasks/{id}`     | Update task (title/desc/completed)   |
| DELETE | `/tasks/{id}`     | Delete task                          |

**Query parameters for GET /tasks/:**

| Param       | Type    | Description                            |
|-------------|---------|----------------------------------------|
| `completed` | boolean | Filter by status (`true` / `false`)    |
| `limit`     | int     | Page size (default 10, max 100)        |
| `offset`    | int     | Skip N records (default 0)             |

**Example — create task:**
```json
POST /tasks/
{ "title": "Buy milk", "description": "Semi-skimmed" }
```

**Example — mark complete:**
```json
PUT /tasks/1
{ "completed": true }
```

### Health

| Method | Endpoint   | Description   |
|--------|-----------|---------------|
| GET    | `/health`  | Health check  |

---

## Running Tests

```bash
pytest -v
```

Expected output:
```
tests/test_main.py::TestRegister::test_register_success         PASSED
tests/test_main.py::TestRegister::test_register_duplicate_email PASSED
tests/test_main.py::TestLogin::test_login_success               PASSED
tests/test_main.py::TestTasks::test_create_task                 PASSED
...
15 passed in 2.31s
```

---

## Docker Deployment

### Build & run with Docker

```bash
docker build -t taskmanager .
docker run -p 8000:8000 --env-file .env taskmanager
```

### Run with docker-compose (includes PostgreSQL)

```bash
# Update DATABASE_URL in .env to:
# DATABASE_URL=postgresql://taskuser:taskpass@db:5432/taskmanager

docker-compose up --build
```

---

## Deploying to Production

### Backend → Render / Railway

1. Push to GitHub
2. Create new **Web Service** on [Render](https://render.com) or [Railway](https://railway.app)
3. Set build command: `pip install -r requirements.txt`
4. Set start command: `uvicorn app.main:app --host 0.0.0.0 --port $PORT`
5. Add all environment variables from `.env.example`
6. For PostgreSQL: provision a managed DB and set `DATABASE_URL`

**Live API:** `https://your-app.onrender.com` *(placeholder)*

### Frontend

The frontend is served automatically by FastAPI from the `/frontend` directory at the root URL `/`. No separate deployment needed.

Alternatively deploy `frontend/index.html` to **Vercel** or **Netlify** as a static site — just update the `API` constant at the top of the JS to point to your deployed backend URL.

---

## Security Notes

- Passwords are hashed with **bcrypt** (never stored in plaintext)
- JWT tokens expire after `ACCESS_TOKEN_EXPIRE_MINUTES`
- Each user can only access **their own tasks** (enforced at query level)
- `SECRET_KEY` must be a long random string in production — never commit it
- CORS is configurable per environment

---

## License

MIT
