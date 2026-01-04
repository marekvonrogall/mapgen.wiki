# Installation Guide

`mapgen` is a Dockerized project for generating bingo boards. It consists of two services:

- `mapgen`: A C# ASP.NET service that handles the bingo board creation logic.
- `imggen`: A Python/Flask service that generates 128x128px board images and handles visual updates.

Both services are containerized and can be run using Docker Compose.
Optionally, Nginx can be used as a reverse proxy to unify API endpoints under a single domain and serve generated map
images.

This guide walks you through pulling the Docker images, configuring environment variables, and running the services with
Docker Compose.

***

## 1. Quick Start

Run mapgen quickly with the following steps. Ideal for developing and testing.

### 1.1 Pull Docker Images

You can pull the prebuilt images directly from GitHub Container Registry:

```bash
docker pull ghcr.io/marekvonrogall/mapgen/mapgen:latest
docker pull ghcr.io/marekvonrogall/mapgen/imggen:latest
```

### 1.2 Minimal Docker Compose Configuration

A minimal `docker-compose.yml`:

```yaml
services:
  # mapgen service
  mapgen:
    image: ghcr.io/marekvonrogall/mapgen/mapgen:latest
    ports:
      - "5001:5001"

  # imggen service
  imggen:
    image: ghcr.io/marekvonrogall/mapgen/imggen:latest
    volumes:
      - imggen-public:/app/public # Required volume for storing images

volumes:
  imggen-public:

```

_Both `mapgen` and `imggen` have default ports configured. To use custom ports, refer to
the [Environment Variables](#21-environment-variables) section._

### 1.3 Starting the Stack

Start all services:

```bash
docker-compose up -d
```

### 1.4 Accessing the API

| Action           | Endpoint                                |
|------------------|-----------------------------------------|
| Create Bingo Map | `POST http://localhost:5001/Map/create` |
| Update Bingo Map | `POST http://localhost:5001/Map/update` |

> [!Note]
> Without Nginx, generated images are not automatically served.
> To access them directly, you would need to configure Flask to serve static files.

## 2. Advanced Configuration

Run mapgen using Nginx as a reverse proxy. Ideal for production environments.

### 2.1 Environment Variables

Both images support dynamic port configuration using environment variables.

| Variable      | Service | Default            | Description                                                                                        |
|---------------|---------|--------------------|----------------------------------------------------------------------------------------------------|
| `MAPGEN_PORT` | mapgen  | 5001               | Port mapgen listens on inside the container                                                        |
| `IMGGEN_PORT` | imggen  | 5000               | Port imggen/gunicorn listens on inside container                                                   |
| `IMGGEN_URL`  | mapgen  | http://imggen:5000 | The internal URL that mapgen uses to communicate with the imggen service within the Docker network |

### 2.2 Full Docker Compose Configuration

A complete `docker-compose.yml` with Nginx reverse proxy:

```yaml
services:
  # mapgen service
  mapgen:
    image: ghcr.io/marekvonrogall/mapgen/mapgen:latest
    environment:
      - MAPGEN_PORT=5001
      - IMGGEN_URL=http://imggen:5000
    ports:
      - "5001:5001"
    networks:
      - bingo-net

  # imggen service
  imggen:
    image: ghcr.io/marekvonrogall/mapgen/imggen:latest
    environment:
      - IMGGEN_PORT=5000
    networks:
      - bingo-net
    volumes:
      - imggen-public:/app/public # Required volume for storing images

  # nginx gateway
  nginx:
    image: nginx:alpine-slim
    ports:
      - "80:80"
      - "443:443"
    networks:
      - bingo-net
    depends_on:
      - mapgen
      - imggen
    volumes:
      - imggen-public:/app/public
      - ./nginx.conf:/etc/nginx/nginx.conf:ro

volumes:
  imggen-public:
networks:
  bingo-net:
```

In this configuration, we’ve added an Nginx reverse proxy and a dedicated Docker network (bingo-net) to allow all
services to communicate internally.

- Ports: mapgen and imggen use environment variables (MAPGEN_PORT and IMGGEN_PORT) to configure their container ports,
  while Nginx exposes 80 and 443 for HTTP/HTTPS access.
- Volumes: The imggen-public volume is shared between imggen and Nginx to serve generated images.
- Networks: Using a dedicated network ensures that mapgen can reach imggen via the internal URL (http://imggen:5000)
  without exposing imggen directly to the host.

## 3. Nginx Reverse Proxy

Use Nginx to unify API endpoints and serve generated map images.

### 3.1 Configuration

Example `nginx.conf`:

```nginx
user nginx;
worker_processes auto;

events { worker_connections 1024; }

http {
    include /etc/nginx/mime.types;
    default_type application/octet-stream;

    server {
        listen 80;
        server_name api.example.com;

        location /ping { proxy_pass http://mapgen:5001/Map/ping; }
        location /create { proxy_pass http://mapgen:5001/Map/create; }
        location /update { proxy_pass http://mapgen:5001/Map/update; }
        location /public { alias /app/public/; autoindex on; }
    }
}
```

- Replace `api.example.com` with your domain (or localhost).
- Nginx routes API requests to `mapgen` and serves images from `imggen`.

### 3.2 Optional HTTPS Setup

To serve content over HTTPS:

- Obtain SSL certificates (e.g., via Let’s Encrypt).
- Mount certificates into the Nginx container.
- Update Nginx to listen on port 443 with ssl directives.
- Adjust Docker Compose to expose port 443.

Reference production-ready configurations:

- [Docker Compose (Deploy)](https://github.com/marekvonrogall/mapgen/blob/main/docker-compose-deploy.yml)
- [Nginx Configuration](https://github.com/marekvonrogall/mapgen/blob/main/src/nginx/nginx.conf)

### 3.3 Accessing the API

| Action              | Endpoint                                        |
|---------------------|-------------------------------------------------|
| Create Bingo Map    | `POST http://api.example.com/create`            |
| Update Bingo Map    | `POST http://api.example.com/update`            |
| Get Bingo Map Image | `GET http://api.example.com/public/<image.png>` |
