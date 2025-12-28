## Installation Guide

The mapgen project consists of two Dockerized services:

- `mapgen`: A C# ASP.NET service that handles the bingo board creation logic.
- `imggen`: A Python/Flask service that generates 128x128px board images and handles visual updates.

Both services are fully containerized, meaning you can run them using Docker Compose.
Using Nginx as reverse proxy to unify API endpoints under a single domain and serve static images from imggen is strongly recommended.

This guide walks you through pulling the Docker images, configuring environment variables, and running the services with Docker Compose.

***

### Docker Images

You can run the prebuilt images directly from GitHub Container Registry:
```bash
docker pull ghcr.io/marekvonrogall/mapgen/mapgen:latest
docker pull ghcr.io/marekvonrogall/mapgen/imggen:latest
```

Both images are ready-to-run but allow dynamic configuration of ports using environment variables.

### Using Docker Compose

Here is a fully functional `docker-compose.yml` example that runs both services along with an Nginx api gateway.

```yaml
services:
  # mapgen service
  mapgen:
    image: ghcr.io/marekvonrogall/mapgen/mapgen:latest
    environment:
      - MAPGEN_PORT=5001
    ports:
      - "5001:5001"

  # imggen service
  imggen:
    image: ghcr.io/marekvonrogall/mapgen/imggen:latest
    environment:
      - IMGGEN_PORT=5000
    ports:
      - "5000:5000"
    volumes:
      - imggen-public:/app/public # Required volume for storing images

  # nginx gateway
  nginx:
    image: nginx:alpine-slim
    ports:
      - "80:80"
      - "443:443"
    depends_on:
      - mapgen
      - imggen
    volumes:
      - imggen-public:/app/public
      - ./nginx.conf:/etc/nginx/nginx.conf:ro

volumes:
  imggen-public:

```

### Configuring a Reverse Proxy using Nginx

To unify API endpoints under a single domain and serve images, use Nginx as a reverse proxy.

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

        location /ping {
            proxy_pass http://mapgen:5001/Map/ping;
        }

        location /create {
            proxy_pass http://mapgen:5001/Map/create;
        }

        location /update {
            proxy_pass http://imggen:5000/generate;
            proxy_set_header Content-Type application/json;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }

        location /public {
            alias /app/public/;
            autoindex on;
        }
    }
}
```

- Replace `api.example.com` with your domain (or localhost).
 
### Optional HTTPS Setup

If you want to serve the mapgen api and imggen images over HTTPS with proper SSL/TLS certificates, 
you will need to configure both Docker Compose and Nginx accordingly.

- mapgen and imggen run as Docker services, and Nginx can act as a reverse proxy to handle HTTPS termination.
- Make sure you have valid SSL certificates (for example, from Let’s Encrypt) mounted into the Nginx container.
- The Compose file and Nginx configuration must include the appropriate ports and listen 443 ssl; directives.

For reference, you can check out this full production-ready setup:

- Docker Compose: [docker-compose-deploy.yml](https://github.com/marekvonrogall/mapgen/blob/main/docker-compose-deploy.yml)
- Nginx Configuration: [nginx.conf](https://github.com/marekvonrogall/mapgen/blob/main/src/nginx/nginx.conf)

### Running the Stack

Start all services:

```bash
docker-compose up -d
```

- mapgen will listen on port 5001
- imggen will listen on port 5000
- Nginx will serve the api on port 80

### Accessing the API

**Without Nginx:**

- Create Bingo Map: POST http://localhost:5001/Map/create
- Update Board Map: POST http://localhost:5000/generate

**With Nginx:**

- Create Bingo Map: POST http://api.example.com/create
- Update Board Map: POST http://api.example.com/update
- Get Bingo Map Image: GET http://api.example.com/public/<image.png>

### Environment Variables

| Variable      | Service | Default | Description                                      |
| ------------- |---------| ------- |--------------------------------------------------|
| `MAPGEN_PORT` | mapgen  | 5001    | Port mapgen listens on inside the container      |
| `IMGGEN_PORT` | imggen  | 5000    | Port imggen/gunicorn listens on inside container |
