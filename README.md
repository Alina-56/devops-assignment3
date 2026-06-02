# Assignment 3: Kubernetes Orchestration & Full DevOps Pipeline

A 3-tier microservice application (Nginx → Flask API → MySQL) deployed using
Docker, Docker Compose, GitHub Actions CI/CD, and Kubernetes on Minikube.

## Architecture

```
[ User ] --> [ Nginx :80 (NodePort 30080) ] --> [ Flask API :5000 ] --> [ MySQL :3306 ]
```

- **Nginx** — Reverse proxy, the external entry point.
- **Flask API** — Python REST backend (health check + CRUD on items).
- **MySQL** — Relational database with persistent storage.

## Project Structure

```
assignment3/
├── app/
│   ├── nginx/          # Nginx Dockerfile + config
│   ├── flask-api/      # Flask app, Dockerfile, requirements
│   └── docker-compose.yml
├── k8s/                # 12 Kubernetes manifests
├── .github/workflows/  # CI/CD pipeline
├── .gitignore
├── start.sh            # One-command cluster startup
└── README.md
```

## Quick Start (Kubernetes)

```bash
chmod +x start.sh
./start.sh
```

Then access the app at the URL printed at the end, or:

```bash
curl http://$(minikube ip):30080/health
```

## Quick Start (Docker Compose)

```bash
cd app
docker compose up -d
curl http://localhost/health
```

## Tech Stack

Docker · Docker Compose · GitHub Actions · Kubernetes · Minikube · MySQL 8.0 · Flask · Nginx

