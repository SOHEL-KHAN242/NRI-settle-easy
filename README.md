<div align="center">
  <h1>NRI Settle Easy 🏡</h1>
  <p><strong>A full-stack relocation and settlement platform helping non-resident Indians plan a move to India.</strong></p>

  <p>
    <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
    <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
    <img src="https://img.shields.io/badge/Node.js_24-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js 24" />
    <img src="https://img.shields.io/badge/Python_3.12-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.12" />
    <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
    <img src="https://img.shields.io/badge/PostgreSQL_16-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL 16" />
    <img src="https://img.shields.io/badge/Docker-2CA5E0?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
  </p>
</div>

---

## 📌 Overview
NRI Settle Easy helps non-resident Indians plan a smooth move back to India. The React application supports **user registration and login**, along with local directories for **housing, education, and transportation**. Relocation plans, checklists, and shared resources are available through the API (with frontend integration currently pending).

---

## 🏗️ MVP Architecture
- **Frontend:** Built with **React** and **Vite** using **Node.js 24**.
- **Backend:** **Uvicorn** runs **FastAPI** on **Python 3.12** and serves both the built frontend site and API together.
- **Database:** **SQLAlchemy** connects to **PostgreSQL 16**, and **Alembic** manages schema migrations.

### Database Schema

| Table | Purpose |
| :--- | :--- |
| **`users`** | Accounts with unique email addresses and hashed passwords. |
| **`relocation_plans`** | Up to one plan per user, enforced by a unique `user_id`. |
| **`checklist_items`** | Tasks linked to a plan by `relocation_plan_id`. New plans start with eight tasks. |
| **`resources`** | Public reference links, unique by category and title. |

> **Note:** Deleting a user cascades to their relocation plan and its tasks. Resources are independent.

---

## 🐳 Run Locally with Docker Compose *(My Contribution)*
Live Docker startup has not yet been verified on all environments. Use a running Docker Engine with Compose v2 or Docker Desktop with Linux containers, and leave host ports **`8000`** and **`5432`** free.

From the repository root, create the root `.env` if it does not already exist.

```sh
cp -n .env.example .env
```

Set `SECRET_KEY` in that file to a long random value. Replace the example value before starting. Compose supplies the database URL, so no `backend/.env` is needed.

```sh
docker compose config -q
docker compose up --build -d
docker compose ps
```

Compose waits for PostgreSQL to become healthy, applies migrations, seeds [the five resources](backend/app/seed_data/resources.json) and starts Uvicorn. Wait for the app to become healthy. If startup fails, run `docker compose logs app postgres`.

| Service | Local URL |
| --- | --- |
| Website | [http://localhost:8000/](http://localhost:8000/) |
| Interactive API docs | [http://localhost:8000/docs](http://localhost:8000/docs) |
| Public resources API | [http://localhost:8000/api/v1/resources](http://localhost:8000/api/v1/resources) |
| Health check | [http://localhost:8000/health](http://localhost:8000/health) |

The seed loader inserts missing category and title pairs. It leaves existing rows unchanged, so older databases may still contain placeholders.

## Shut down

Run `docker compose stop` to stop the containers temporarily or `docker compose down` to remove the containers and network. Both preserve the PostgreSQL volume.

## Contribution

This project made in group with 18 member and 1 group leader

 Group leader : Kusumanjali
 
 team member:  Sohel khan 
 
 Task: Containerise the application using Docker compose and Dockerfile. ( I write Docker file and compose file as well and run it successfully )

Team leader repo link: https://github.com/Kusumanjali-29/NRI-settle-easy.git
 
