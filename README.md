# Docker  Practical Task

## 📌 Overview

This project demonstrates the practical implementation of fundamental Docker concepts, including Docker images, containers, Dockerfiles, volumes, networks, Docker Compose, and Docker Hub.

A simple HTML web application was containerized using Nginx and Docker. A multi-container application was also deployed using Docker Compose with an Nginx web service and Redis service.

---

## 🎯 Objectives

The objectives of this practical task are:

* Install and verify Docker.
* Pull images from Docker Hub.
* Create and manage Docker containers.
* Build a custom Docker image using a Dockerfile.
* Run an HTML application inside a Docker container.
* Configure persistent storage using Docker Volumes.
* Create and use a custom Docker Network.
* Deploy a multi-container application using Docker Compose.
* Push a custom Docker image to Docker Hub.
* Understand the basic architecture and components of Docker.

---

## 🛠️ Technologies and Tools Used

* Docker Desktop
* Docker Engine
* Docker CLI
* Docker Compose
* Nginx
* Redis
* Docker Hub
* Git
* GitHub
* Visual Studio Code
* HTML

---

## 📁 Project Structure

```text
Docker-Projects/
│
├── Dockerfile
├── compose.yaml
├── index.html
├── README.md
│
└── screenshots/
    ├── 01-docker-installed.png
    ├── 02-docker-images.png
    ├── 03-running-containers.png
    ├── 03-nginx-webpage.png
    ├── 04-custom-docker-image.png
    ├── 04-my-docker-website.png
    ├── 05-docker-volume.png
    ├── 06-docker-network.png
    ├── 07-compose-containers.png
    ├── 07-compose-website.png
    └── 08-dockerhub-repository.png
```

---

# 🐳 Practical Tasks Completed

## 1. Docker Installation and Verification

Docker Desktop was installed and Docker CLI commands were used to verify the installation.

The installation was tested using:

```bash
docker --version
docker run hello-world
```

---

## 2. Pulling an Image from Docker Hub

The Nginx image was downloaded from Docker Hub using:

```bash
docker pull nginx
```

The downloaded images were verified using:

```bash
docker images
```

---

## 3. Creating and Managing Docker Containers

An Nginx container was created and exposed through port 8081:

```bash
docker run -d -p 8081:80 --name my-nginx nginx
```

Container status was checked using:

```bash
docker ps
```

Basic container management commands such as `docker start`, `docker stop`, `docker ps`, and `docker ps -a` were also practiced.

---

## 4. Building a Custom Docker Image

A custom Docker image was created using a Dockerfile.

The Dockerfile uses Nginx as the base image and copies the HTML application into the Nginx web directory.

The image was built using:

```bash
docker build -t narinder-docker-app .
```

The image was verified using:

```bash
docker images
```

---

## 5. Running the HTML Application

The custom Docker image was used to create a container:

```bash
docker run -d -p 8082:80 --name narinder-web narinder-docker-app
```

The application was accessed through:

```text
http://localhost:8082
```

The webpage displays a simple Docker practical task message and demonstrates that the HTML application is running inside a Docker container.

---

## 6. Docker Volumes

A Docker volume named `docker-data` was created for persistent storage:

```bash
docker volume create docker-data
```

The volume was verified using:

```bash
docker volume ls
docker volume inspect docker-data
```

The volume was mounted into an Nginx container:

```bash
docker run -d -p 8083:80 --name volume-nginx -v docker-data:/usr/share/nginx/html nginx
```

---

## 7. Docker Network

A custom bridge network named `docker-network` was created:

```bash
docker network create docker-network
```

The network was verified using:

```bash
docker network ls
docker network inspect docker-network
```

The `narinder-web` container was connected to the custom network.

---

## 8. Docker Compose

A multi-container application was created using Docker Compose.

The application consists of:

* Nginx web service
* Redis service
* Custom Docker network
* Persistent Redis volume

The application was started using:

```bash
docker compose up -d --build
```

The running services were verified using:

```bash
docker compose ps
```

The web application was accessed through:

```text
http://localhost:8084
```

---

## 9. Docker Hub

The custom Docker image was tagged for Docker Hub:

```bash
docker tag narinder-docker-app:latest narinder15/narinder-docker-app:latest
```

The image was pushed using:

```bash
docker push narinder15/narinder-docker-app:latest
```

### Docker Hub Repository

**Repository:** `narinder15/narinder-docker-app`

---

# 🏗️ Dockerfile

The custom image is created using the following Dockerfile:

```dockerfile
FROM nginx:alpine

COPY index.html /usr/share/nginx/html/index.html

EXPOSE 80
```

---

# ⚙️ Docker Compose

The Docker Compose configuration contains two services:

* `web` — custom Nginx-based HTML application
* `redis` — Redis container

The services communicate through a custom Compose network, while Redis uses a persistent volume.

---

# 📸 Screenshots

The `screenshots` directory contains evidence of the practical implementation, including:

1. Docker installation
2. Docker images
3. Running containers
4. Nginx webpage
5. Custom Docker image
6. Custom Docker website
7. Docker volume
8. Docker network
9. Docker Compose containers
10. Docker Compose website
11. Docker Hub repository

---

# 📚 Concepts Covered

Through this practical task, the following Docker concepts were implemented:

* Docker Architecture
* Docker Images
* Docker Containers
* Dockerfile
* Docker Volumes
* Docker Networks
* Docker Compose
* Docker Hub
* Container Port Mapping
* Image Building
* Container Management
* Multi-container Applications

---

# 👨‍💻 Author

**Narinder Kumar**

Computer Science and Engineering Student

Docker Practical Task — 2026
