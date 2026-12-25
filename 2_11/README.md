# 2.11 Your dev env

## English

For this exercise I containerized a development environment for the example application (React frontend, Go backend, Redis, Postgres and Nginx).

### What was done

- **Frontend (React)** – built from example-app/frontend, image michalbaranskidev/example-frontend, served with serve on port 5001 (internal Docker network).
- **Backend (Go)** – built from example-app/backend, image michalbaranskidev/example-backend, listening on port 8080 (internal Docker network).
- **Postgres database** – postgres:16 image, data stored on a bind mount at ./database.
- **Redis** – redis:7 image, used by the backend as a cache.
- **Nginx** – reverse proxy on host port 8000:
  - / -> frontend:5001
  - /api/ -> backend:8080

### How to run

    cd 2_03-10
    docker compose up -d

The application is available at http://localhost:8000.

### Environment variables

The backend connects to the databases using Docker Compose service names:
- POSTGRES_HOST=db
- REDIS_HOST=redis
- REQUEST_ORIGIN=http://localhost:8000

With this setup, the whole development environment starts with a single docker compose up command.

---

## Polski

W ramach æwiczenia skonteneryzowa³em œrodowisko deweloperskie dla przyk³adowej aplikacji (frontend React, backend Go, Redis, Postgres oraz Nginx).

### Co zosta³o zrobione

- **Frontend (React)** – zbudowany z example-app/frontend, obraz michalbaranskidev/example-frontend, serwowany przez serve na porcie 5001 (wewn¹trz sieci Dockera).
- **Backend (Go)** – zbudowany z example-app/backend, obraz michalbaranskidev/example-backend, nas³uchuje na porcie 8080 (wewn¹trz sieci Dockera).
- **Baza Postgres** – obraz postgres:16, dane trzymane na bind mount ./database.
- **Redis** – obraz redis:7, u¿ywany przez backend jako cache.
- **Nginx** – reverse proxy na porcie hosta 8000:
  - / -> frontend:5001
  - /api/ -> backend:8080

### Jak uruchomiæ

    cd 2_03-10
    docker compose up -d

Aplikacja dostêpna jest pod http://localhost:8000.

### Zmienne œrodowiskowe

Backend ³¹czy siê z bazami przez nazwy us³ug w sieci Docker Compose:
- POSTGRES_HOST=db
- REDIS_HOST=redis
- REQUEST_ORIGIN=http://localhost:8000

Dziêki temu ca³e œrodowisko deweloperskie odpala siê jednym poleceniem docker compose up.
