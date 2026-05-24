# Node + MongoDB Docker Networking Demo

This project demonstrates container-to-container communication using Docker custom networks.

---

# Tech Used

- Node.js
- Express.js
- MongoDB
- Docker

---

# Project Goal

The goal of this project is to understand:

- Docker images
- Docker containers
- Docker networking
- Custom bridge networks
- Port mapping
- Container communication using container names

---

# Project Structure

```bash
mongo-network-demo/
│
├── Dockerfile
├── package.json
├── app.js
├── .gitignore
└── README.md
```

---

# Application Flow

```text
Browser
   │
   ▼
Node.js Container (my-node-container)
   │
   ▼
MongoDB Container (mongo-db)
```

Both containers communicate through a custom Docker network.

---

# Docker Concepts Learned

## 1. Docker Image

A Docker image is a blueprint/template used to create containers.

Build image:

```bash
docker build -t my-node-app .
```

---

## 2. Docker Container

A container is a running instance of an image.

Run container:

```bash
docker run -d --name my-node-container my-node-app
```

---

## 3. Docker Networking

Docker containers inside the same custom bridge network can communicate using container names.

MongoDB container name:

```bash
mongo-db
```

Mongo connection URL used in Node app:

```js
mongodb://mongo-db:27017/testdb
```

Here:

- `mongo-db` → container name
- `27017` → MongoDB default port
- `testdb` → database name

Docker automatically resolves the container name to the container IP address.

---

# Step-by-Step Setup

## Step 1 — Create Docker Network

Create a custom bridge network:

```bash
docker network create my-network
```

Check available networks:

```bash
docker network ls
```

---

## Step 2 — Start MongoDB Container

```bash
docker run -d \
--name mongo-db \
--network my-network \
mongo
```

---

## Step 3 — Build Node.js Docker Image

```bash
docker build -t my-node-app .
```

---

## Step 4 — Run Node.js Container

```bash
docker run -d \
--name my-node-container \
--network my-network \
-p 3000:3000 \
my-node-app
```

---

# Check Running Containers

```bash
docker ps
```

---

# View Container Logs

## Node Container Logs

```bash
docker logs my-node-container
```

## MongoDB Container Logs

```bash
docker logs mongo-db
```

---

# Verify Network Connection

Inspect custom network:

```bash
docker network inspect my-network
```

You should see both containers connected inside the network.

---

# Test Application

Open browser:

```text
http://localhost:3000
```

Expected output:

```text
Node + MongoDB Working
```

---

# Useful Docker Commands

## Stop Container

```bash
docker stop my-node-container
```

---

## Remove Container

```bash
docker rm my-node-container
```

---

## Remove Image

```bash
docker rmi my-node-app
```

---

## List Docker Networks

```bash
docker network ls
```

---

## Remove Docker Network

```bash
docker network rm my-network
```

---

# Key Learning

- Docker images are templates used to create containers
- Containers are isolated environments
- Custom Docker networks allow containers to communicate
- Container names work like hostnames inside Docker networks
- Node.js container can communicate with MongoDB container using:

```js
mongodb://mongo-db:27017/testdb
```

---

# Future Improvements

- Add Docker Compose
- Add MongoDB volume persistence
- Add frontend container
- Add environment variables
- Add CI/CD pipeline

---

# Author

Shreya Sahu
