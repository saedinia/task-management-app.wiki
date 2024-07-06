# Setup Guide

This guide will help you set up and run the project using Docker.

## Prerequisites

- Docker installed on your machine
- Docker Compose installed on your machine

## Steps

1. **Clone the repository**

    ```bash
    git clone https://github.com/saedinia/task-management-app.git
    cd task-management-app
    ```

2. **Build and run the Docker containers**

    ```bash
    docker-compose up --build -d
    ```

3. **Access the application**

    - Frontend (Next.js): Open your browser and go to [http://localhost](http://localhost)
    - Backend API (Symfony): Open your browser and go to [http://localhost/api](http://localhost/api)

## Docker Services

- **symfony-app**: The Symfony backend application.
- **nextjs-app**: The Next.js frontend application.
- **postgres**: The PostgreSQL database.
- **nginx-webserver**: The Nginx web server.

## Docker Compose Configuration

Here is the updated `docker-compose.yml` configuration for the project:

```yaml
services:
  symfony:
    build:
      context: ./symfony
      dockerfile: Dockerfile
    container_name: symfony-app
    restart: unless-stopped
    tty: true
    ports:
      - "8000:8000"
    volumes:
      - ./symfony:/var/www
    networks:
      - app-network
    environment:
      - DATABASE_URL=postgresql://postgres:postgres@postgres:5432/task-management

  nextjs:
    build:
      context: ./nextjs
      dockerfile: Dockerfile
    container_name: nextjs-app
    restart: unless-stopped
    ports:
      - "3000:3000"
    volumes:
      - ./nextjs:/usr/src/app
    networks:
      - app-network

  postgres:
    image: postgres:13
    container_name: postgres
    restart: unless-stopped
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: task-management
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data
    networks:
      - app-network

  webserver:
    image: nginx:alpine
    container_name: nginx-webserver
    restart: unless-stopped
    tty: true
    ports:
      - "80:80"
    volumes:
      - ./nginx/conf.d:/etc/nginx/conf.d
      - ./symfony/public:/var/www/public
    networks:
      - app-network

networks:
  app-network:
    driver: bridge

volumes:
  pgdata:
    driver: local
