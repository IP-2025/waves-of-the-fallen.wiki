![DockerBackend](https://github.com/user-attachments/assets/f82a3a30-0ea4-45af-8c4d-248a8b7d79af)

This project uses Docker to containerize both the backend and the database. Follow the steps below to get the application up and running in your local environment.

### Prerequisites
- Ensure Docker is installed and running on your system.
- [Installation](https://www.docker.com/products/docker-desktop/)
- **Recommended**: Docker Compose (usually included with Docker Desktop).

To verify Docker is installed, run:
```bash
docker --version
docker compose version
```

### Docker Compose
- The Docker images for both the backend and database are built and managed using Docker Compose.
- For Docker Compose to work correctly, a .env file is required in the backend/ directory. This file contains important environment variables such as the database URL, ports, and secrets.

> [!CAUTION]
> Never commit a `.env` file.
- The repository includes a .env-template file that can be used as a starting point.
```bash
# Navigate to the backend directory
cd backend

# Copy the template to create your .env file
cp .env-template .env
```
- to start the docker containers run in the `backend/` dir this command:
```bash
docker compose up --build
```
- after the containers have started correctly you can check them in docker-desktop or:
```bash 
docker ps
```

### Docker Containers
The docker compose will create 3 docker containers:
1. For the nodejs express backend
2. For the postgreSQL databse 
3. For the prisma studio UI

#### Prisma Studio
- prisma studio is a helpful web UI
- makes it possible to look into the database and the tables 
- after the containers is running you can check the web ui under http://localhost:5555