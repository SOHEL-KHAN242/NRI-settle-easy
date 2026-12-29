<div align="center">
  <h1>NRI Settle Easy 🏡</h1>
  <p><strong>A full-stack relocation and settlement platform designed for NRIs moving back to India.</strong></p>

  <p>
    <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
    <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
    <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
    <img src="https://img.shields.io/badge/Docker-2CA5E0?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
  </p>
</div>

---

## ✨ Key Features
- **Authentication & Security:** Login and registration flow with validation, failed-attempt lockout protection, and protected dashboard routes.
- **Relocation Dashboard:** Interactive MVP dashboard to track settlement checklists and relocation plans.
- **Resource Directory:** Dedicated modules for **Housing**, **Education**, and **Transportation**.
- **REST API Backend:** Structured backend with FastAPI, SQLAlchemy/Alembic database migrations, and automated unit tests (`pytest`).
- **Dockerized Setup:** Ready-to-run multi-stage `Dockerfile` and `docker-compose.yml` configuration.

---

## 🛠️ Tech Stack
- **Frontend:** React, Vite, CSS
- **Backend:** Python, FastAPI, Alembic, Pytest
- **DevOps:** Docker, Docker Compose

---

## 📂 Project Structure
```text
NRI-settle-easy/
├── backend/              # FastAPI backend, models, schemas, Alembic migrations & tests
├── public/               # Static assets
├── src/                  # React frontend (components, pages, data, styles)
├── Dockerfile            # Multi-stage Docker build
├── docker-compose.yml    # Container orchestration
└── package.json          # Frontend dependencies
