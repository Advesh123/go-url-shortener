# 🚀 URL Shortener (Go + Redis + Docker)

A simple **URL shortening service** built with **Golang** and **Redis**, containerized using **Docker** and orchestrated with **Docker Compose**.

---

## 📌 Features
- Shorten long URLs into tiny ones.
- Redirect short URLs back to the original.
- Fast key-value storage using Redis.
- Runs in containers for easy setup.

---

## 🛠️ Tech Stack
- **Go (Fiber framework)** → API server
- **Redis** → Database for storing URLs
- **Docker & Docker Compose** → Containerization

---

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/advesh123/go-url-shortener.git
   cd go-url-shortener

2. Start the project with Docker
    ```bash
    docker-compose up --build
