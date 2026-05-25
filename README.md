# ClipShare — Cloud Video Platform

A scalable, containerised video-sharing platform built with **React**, **Flask**, and **Azure** cloud services. Users can upload, search, like, and stream videos through a clean web interface backed by Azure Cosmos DB and Azure Blob Storage.

---

## Table of Contents

- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Prerequisites](#prerequisites)
- [Local Development](#local-development)
- [Environment Variables](#environment-variables)
- [Docker (Full Stack)](#docker-full-stack)
- [Azure Deployment](#azure-deployment)
- [API Reference](#api-reference)
- [Project Structure](#project-structure)

---

## Architecture

```
┌──────────────┐     REST/JSON     ┌──────────────────┐
│  React SPA   │ ───────────────▶  │   Flask API       │
│  (port 3000) │                   │   (port 8000)     │
└──────────────┘                   └────────┬──────────┘
                                            │
                        ┌───────────────────┼────────────────────┐
                        ▼                   ▼                    ▼
               Azure Cosmos DB     Azure Blob Storage     ML Server
               (video metadata)    (video files)          (optional)
```

- The **frontend** is a Create React App SPA served via Nginx in production.
- The **backend** is a Flask API that falls back to a local JSON file when Azure credentials are absent, making local development credential-free.
- All sensitive configuration is injected via environment variables — nothing is hardcoded.

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 18, Create React App |
| Backend | Python 3.11, Flask 3, Gunicorn |
| Database | Azure Cosmos DB (SQL API) |
| Storage | Azure Blob Storage |
| AI/Vision | Azure Cognitive Services (Computer Vision) |
| Container | Docker, Docker Compose, Nginx |
| Cloud | Microsoft Azure (App Service, ACR) |

---

## Prerequisites

- **Node.js** 18+ and npm
- **Python** 3.11+
- **Docker** & Docker Compose (for containerised runs)
- **Azure CLI** `az` (only for cloud deployment)

---

## Local Development

### 1. Backend

```bash
cd clipshare-backend

# Create and activate a virtual environment
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Copy the env template and fill in your values (optional for local dev)
cp .env.example .env

# Run the dev server
python app.py
```

Backend available at **http://localhost:8000**

> Without Azure credentials the backend automatically uses `local_videos.json` as its data store — no cloud account needed for development.

---

### 2. Frontend

```bash
cd clipshare-frontend

npm install
npm start
```

Frontend available at **http://localhost:3000**

---

## Environment Variables

Copy `clipshare-backend/.env.example` to `clipshare-backend/.env` and fill in the values.

| Variable | Description | Required |
|----------|-------------|----------|
| `COSMOS_ENDPOINT` | Azure Cosmos DB account endpoint URL | No (falls back to local JSON) |
| `COSMOS_KEY` | Azure Cosmos DB primary key | No |
| `STORAGE_CONNECTION_STRING` | Azure Blob Storage connection string | No (falls back to local uploads) |
| `ML_SERVER_URL` | URL of the optional ML inference server | No |
| `PORT` | Port the Flask app listens on | No (default: 8000) |

**Never commit real credentials.** `.env` files are git-ignored by this repository.

---

## Docker (Full Stack)

Run the entire platform (backend + frontend + optional ML server) with a single command:

```bash
# Optional: set Azure credentials for cloud storage
export COSMOS_ENDPOINT=...
export COSMOS_KEY=...
export STORAGE_CONNECTION_STRING=...

docker-compose -f docker/docker-compose.yml up --build
```

| Service | URL |
|---------|-----|
| Frontend | http://localhost:3000 |
| Backend API | http://localhost:8000 |
| ML Server | http://localhost:5000 |

---

## Azure Deployment

The included `deploy.sh` script provisions all required Azure resources and deploys container images to Azure App Service automatically.

```bash
# Log in to Azure first
az login

# Run the automated deployment (takes ~5–10 minutes)
./deploy.sh
```

The script will:
1. Create a Resource Group, Cosmos DB account, and Blob Storage account
2. Build Docker images and push them to Azure Container Registry
3. Deploy backend and frontend as Azure Web Apps
4. Wire up environment variables and CORS

After deployment the script prints the live URLs.

---

## API Reference

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/health` | Health check |
| `GET` | `/api/videos` | List all videos |
| `POST` | `/api/videos/upload` | Upload a new video |
| `GET` | `/api/search?q=<term>` | Search videos by title/description |
| `POST` | `/api/videos/<id>/like` | Like a video |
| `POST` | `/api/videos/<id>/view` | Increment view count |
| `GET` | `/api/stats` | Platform-wide statistics |

---

## Project Structure

```
cloud-video-platform/
├── clipshare-backend/          # Flask REST API
│   ├── app.py                  # Application entry point & routes
│   ├── requirements.txt        # Python dependencies
│   ├── .env.example            # Environment variable template
│   ├── services/
│   │   ├── cognitive_services.py   # Azure Computer Vision integration
│   │   └── performance_profiler.py # Request profiling utilities
│   ├── tests/                  # Pytest test suite
│   └── uploads/videos/         # Local video storage (git-ignored)
│
├── clipshare-frontend/         # React SPA
│   ├── src/
│   │   ├── components/         # UI components (VideoGrid, UploadForm, …)
│   │   ├── utils/              # API client, date helpers
│   │   └── constants/          # API endpoint constants
│   └── public/
│       └── config.js           # Runtime configuration (injected by Docker)
│
├── docker/                     # Container configuration
│   ├── docker-compose.yml      # Multi-service orchestration
│   ├── Dockerfile.backend
│   ├── Dockerfile.frontend
│   ├── Dockerfile.ml-server
│   └── nginx.conf              # Reverse proxy config
│
├── deploy.sh                   # One-command Azure deployment script
├── deploy-simple.sh            # Simplified deployment variant
├── run-backend.sh              # Local backend helper
└── run-frontend.sh             # Local frontend helper
```

---

## License

MIT
