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

### 1. Configure Environment
From the repository root, create the root `.env` file if it does not already exist:

```bash
cp -n .env.example .env
