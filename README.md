# 🚀 n8n + PostgreSQL (Local Docker Setup)

A lightweight local environment to run **n8n** with **PostgreSQL** using Docker and Docker Compose.  
This setup is intended for **local development and testing only**.

---

## 📦 Requirements

- Docker Desktop v4+  
- Docker Compose v2+  

---

## ⚡ Quick Start

Run the stack in the background:

```bash
docker compose up -d
```

Stop containers:

```bash
docker compose down
```

---

## 🌐 Access n8n

| Service | URL |
|---------|-----|
| n8n Editor UI | http://localhost:5678 |

---

## 🗄️ Data Persistence

This setup creates two persistent Docker volumes:

| Volume | Description |
|--------|--------------|
| `docker_n8n_n8n_data` | Stores n8n configuration and workflows |
| `docker_n8n_postgres_data` | Stores PostgreSQL database data |

To view volumes:

```bash
docker volume ls
```

---

## 🔧 Environment Variables

Edit the `.env` file to adjust settings:

| Variable | Description | Default |
|----------|--------------|----------|
| `N8N_ENCRYPTION_KEY` | Required to encrypt credentials | change_me |
| `POSTGRES_USER` | DB username | n8n |
| `POSTGRES_PASSWORD` | DB password | n8n |
| `POSTGRES_DB` | Database name | n8n |

---

## 🛠️ Useful Commands

View logs:

```bash
docker compose logs -f
```

Restart n8n only:

```bash
docker compose restart n8n
```

Rebuild from scratch (⚠️ deletes all data):

```bash
docker compose down -v
docker volume rm docker_n8n_n8n_data docker_n8n_postgres_data
docker compose up -d
```

---

## 🧠 Backup & Restore (Local)

### Backup PostgreSQL data:

```bash
docker exec -t docker_n8n-postgres-1 pg_dump -U n8n n8n > backup.sql
```

### Restore:

```bash
cat backup.sql | docker exec -i docker_n8n-postgres-1 psql -U n8n n8n
```

---

## ✅ Status

This setup is suitable for:

- Local development  
- Testing workflows  
- Evaluating n8n features  

❌ Not recommended for Production (missing SSL, scaling, security hardening).

---

## 📍 Folder Structure

```
your-folder/
│ docker-compose.yml
│ .env
└─ README.md
```

---

Happy automating! ⚙️
