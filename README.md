# SprintForge

SprintForge is a Docker-first, full-stack collaborative SDE project delivery application.
It provides projects, Kanban task management, issues, comments, sprint planning, project membership,
RBAC roles (Owner / Admin / Member / Viewer), notifications, activity history, and real-time
WebSocket updates — all backed by Django REST Framework, Django Channels

---

## Architecture

```
         INTERNET
             │
             ▼
     ┌───────────────┐
     │   
     │   HTTPS/  │  :443
     └───────┬───────┘
             │
       ┌─────┴──────┐
       │             │
       ▼             ▼
  Next.js :3000  
                     │
          ┌──────────┴                     │
          ▼             
    PostgreSQL :5432    
    (persistent vol)    

Public ports: **22** (SSH), **80** (HTTP→HTTPS), **443** (HTTPS).  
All other ports are internal to Docker.

---

## Local Development

### Prerequisites

- Docker Engine + Docker Compose plugin
- (Optional) Python 3.13 + Node 22 for running outside Docker

### Quick start

```bash
git clone https://github.com/YOUR_ORG/sprintforge.git
cd sprintforge
cp .env.example .env    # edit the file — see comments inside
docker compose up --build
```

Open http://localhost:3000, create an account, create a project, add tasks.

- Frontend: http://localhost:3000
- Backend API: http://localhost:8000/api/
- Django Admin: http://localhost:8000/admin/
- Health check: http://localhost:8000/health/

Migrations run automatically on backend startup in development.

### Running without Docker (SQLite)

```bash
# Backend
cd backend
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
# .env is loaded automatically from the project root — ensure DATABASE_ENGINE and SQLITE_NAME are set
python manage.py migrate
daphne -p 8000 config.asgi:application

# Frontend (separate terminal)
cd frontend
npm install
npm run dev
```

---

