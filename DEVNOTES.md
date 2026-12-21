# DEVNOTES

These are general development instructions


## Backend

1. Once the environment is setup ensure you setup pre-commit correctly `pip3 install pre-commit`
1. With virtualenv activated do `pre-commit install` from project's root directory


## Docker Instructions

These are general development instructions for setting up the project.

1.  Option 1: Docker Setup (Without Dev Container)
2.  Option 2: VS Code Dev Container Setup

**Note:** Devcontainers have a good IDE integration as opposed to
running `docker compose up.`

### Option 1: Docker Setup (Without Dev Container)

Prerequisites:

1.  Docker installed
2.  Docker Compose installed

#### Steps

1.  Clone the repository

    ``` sh
    git clone <repo-url>
    cd <repo-name>
    ```

2.  Create environment file:

    ``` sh
    cp backend/rosie/example.env backend/rosie/.env
    ```

3.  Build Docker images `docker compose build.`

4.  Start the containers `docker compose up -d.`

5.  Check running containers `docker compose ps`

You should see **rosie-backend**, **rosie-frontend**, **rosie-docs**, and **rosie-db**.

The application should now be running (see [Access the Application](#access-the-application)). Docs live-reloads on save.

To stop `docker compose down.`

### Option 2: Docker Setup (Using Dev Container)

This guide will help you set up the rosie project using **Docker + VS
Code Dev Containers**.

## Prerequisites

### 1. Install Docker & Docker Compose

#### Install Docker (Ubuntu/Linux)

``` bash
sudo apt update
sudo apt install -y docker.io
sudo systemctl start docker
sudo systemctl enable docker
```

#### Add your user to Docker group (avoid sudo)

``` bash
sudo usermod -aG docker $USER
newgrp docker
```

#### Verify installation

``` bash
docker --version
docker compose version
```

### 2. Install VS Code

Download and install from: https://code.visualstudio.com/

### 3. Install Required VS Code Extension

Open VS Code → Extensions → install:

-   **Dev Containers** (by Microsoft)

## Project Setup

### 1. Create a working directory

``` bash
mkdir ~/Code
cd ~/Code
```

### 2. Clone the repository

``` bash
git clone <your-repo-url>
cd rosie
```

### 3. Setup environment variables

Go to backend directory:

``` bash
cd backend/rosie
```

Copy example env file:

``` bash
cp example.env .env
```

## Running the Project

### 1. Open project in VS Code

From project root:

``` bash
code .
```

### 2. Reopen in Dev Container

-   Press: `Ctrl + Shift + P`
-   Search: **Dev Containers: Reopen in Container**
-   Click it

It will take \~5--10 minutes to: - Build Docker images - Start
containers - Install dependencies

## Verify Containers

To check running containers:

``` bash
docker ps
```

You should see: - Backend (Django / `rosie-backend`) - Frontend (`rosie-frontend`) - Docs (`rosie-docs`) - PostgreSQL (`rosie-db`)

Ports **8000**, **3000**, and **3001** are forwarded by the Dev Container.

## Access the Application

| Service | URL | Notes |
|---|---|---|
| Backend | http://localhost:8000 | Django API and admin |
| Frontend | http://localhost:3000 | Next.js app; Docs links go to :3001 |
| Docs | http://localhost:3001 | Docusaurus; live-reloads on save |
| PostgreSQL | localhost:5432 | Database |

Edit MDX under `docs/rosie/docs/` and refresh http://localhost:3001 — no image rebuild.

The app uses `NEXT_PUBLIC_DOCS_URL` (default `http://localhost:3001`). Docs Log In / Get Started use `APP_URL` (default `http://localhost:3000`).

## Django Admin Credentials

Check your `.env` file:

``` env
DJANGO_SUPERUSER_USERNAME=rosie
DJANGO_SUPERUSER_PASSWORD=admin123
```

Use these credentials to log in.

## Notes

-   Containers start automatically via Dev Container setup (`docker-compose.dev.yml`)
-   Option 1 uses `docker-compose.yml`; both include the docs service with live reload
-   No need to manually run migrations or create superuser
-   Everything is handled via Docker + entrypoint script
-   Docs live-reloads on save at http://localhost:3001 (no image rebuild)

## Troubleshooting

### Containers not running?

``` bash
docker ps -a
docker logs <container-name>
```

### Rebuild containers

```bash
docker compose down -v
docker compose up --build
```
