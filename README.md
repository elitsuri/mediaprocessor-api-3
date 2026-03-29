# MediaProcessor API

> Cloud media processing for images, video, and audio

## ✨ Features
- User authentication with JWT
- CRUD operations for main resources
- RESTful API with proper status codes
- Database migrations and seed data
- Docker containerization

## 🧰 Tech Stack
FastAPI, Python, PostgreSQL, Docker, Redis

## 🏗️ Architecture
Backend service with FastAPI, frontend user interface, and database persistence

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- SQLite / PostgreSQL

### Setup

```bash
# Clone the repository
git clone https://github.com/elitsuri/mediaprocessor-api
cd mediaprocessor-api

# Copy environment variables
cp .env.example .env
```

### Run

```bash
docker compose up --build
```
