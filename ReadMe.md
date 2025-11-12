# Docker Containerization Lab

This lab demonstrates containerizing a Flask application with Redis using Docker.

## Prerequisites
- Docker installed on your system
- Docker Compose installed (usually comes with Docker Desktop)

## Project Structure
- `app.py` - Flask application that connects to Redis
- `Dockerfile` - Instructions to build the Flask app container
- `docker-compose.yml` - Orchestrates Flask and Redis services
- `requirements.txt` - Python dependencies

## Method 1: Using Docker Compose (Recommended)

This is the easiest way to run both the Flask app and Redis together:

```bash
# Build and start all services
docker-compose up --build

# Or run in detached mode (background)
docker-compose up -d --build

# View logs
docker-compose logs -f

# Stop all services
docker-compose down
```

Access the application at: http://localhost:4000

## Method 2: Using Docker Commands Manually

### Step 1: Build the Docker image
```bash
docker build --tag=hellodocker .
```

### Step 2: View available images
```bash
docker image ls
```

### Step 3: Start Redis container
```bash
docker run -d --name redis redis:alpine
```

### Step 4: Start Flask application container
```bash
docker run -p 4000:80 --link redis:redis --name flask-app hellodocker
```

### Step 5: View running containers
```bash
docker container ls
```

### Step 6: Stop containers
```bash
docker container stop CONTAINER_ID
# Or by name
docker container stop flask-app redis
```

### Step 7: Remove containers
```bash
docker container rm flask-app redis
```

## Useful Docker Commands

```bash
# View all containers (including stopped)
docker container ls -a

# View container logs
docker logs CONTAINER_ID

# Execute command in running container
docker exec -it CONTAINER_ID /bin/bash

# Remove unused images
docker image prune

# Remove all stopped containers
docker container prune
```

## Testing

1. Open your browser and navigate to http://localhost:4000
2. Refresh the page multiple times - you should see the visit counter increment
3. The page displays:
   - A greeting message
   - The container hostname
   - The number of visits (stored in Redis)

## Troubleshooting

- If Redis connection fails, ensure Redis container is running and accessible
- Check container logs: `docker logs CONTAINER_ID`
- Verify ports are not already in use: `netstat -an | grep 4000` (Linux/Mac) or `netstat -an | findstr 4000` (Windows)