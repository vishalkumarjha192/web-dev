# Lesson 19 – Docker & Deployment of Node.js Backend

> Category: Deployment

## Learning objectives
Understand Docker, containers vs VMs, Docker architecture, Dockerfile, images, containers, volumes, networks, Compose, environment variables and cloud deployment.

## Containers vs VMs
A VM includes a guest OS on virtualized hardware. Containers isolate application processes while sharing the host kernel.

| VM | Container |
|---|---|
| Guest OS included | Shares host kernel |
| Usually heavier | Usually lighter |
| Separate OS environment | Process isolation |

## Docker architecture
```text
Docker CLI -> Docker Engine/API -> Docker daemon
                                  |-- images
                                  |-- containers
                                  |-- networks
                                  `-- volumes
```

## Dockerfile example
```dockerfile
FROM node:22-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev
COPY . .
ENV NODE_ENV=production
EXPOSE 5000
CMD ["node", "src/server.js"]
```
Adapt Node version and entry point. Use `.dockerignore` to exclude `node_modules`, `.git`, local secrets and unnecessary files.

## Build and run
```bash
docker build -t student-backend:v1 .
docker run --rm -p 5000:5000 student-backend:v1
```

## Images and containers
- Image: packaged template/layers.
- Container: running or stopped instance created from an image.

## Volumes and networks
Volumes persist data outside a container lifecycle. Docker networks allow containers to communicate; Compose services can usually connect by service name.

## Compose example
```yaml
services:
  backend:
    build: .
    ports:
      - "5000:5000"
    environment:
      MONGODB_URI: mongodb://mongo:27017/studentdb
    depends_on:
      - mongo
  mongo:
    image: mongo:7
    volumes:
      - mongo_data:/data/db
volumes:
  mongo_data:
```
`depends_on` alone does not guarantee database readiness; add health checks/retry logic.

## Environment variables and secrets
Use local `.env` only for development, exclude it from Git, and never bake production secrets into image layers. Inject secrets at runtime through platform secret management.

## Cloud deployment
Platforms in the learning sequence: Render and Railway; Vercel commonly hosts frontends/serverless workloads, so verify suitability for the exact backend architecture.

Deployment steps: push code, configure build/start or Dockerfile, set environment variables, configure database access, bind the platform port, add health checks, test APIs and inspect logs.

## Interview / viva
1. Docker?
2. Container vs VM?
3. Image vs container?
4. What is Dockerfile?
5. What is a volume?
6. What is Docker Compose?
7. Why not bake secrets into images?

## Assignments
1. Dockerize Express.
2. Run backend and MongoDB with Compose.
3. Persist data with a volume.
4. Configure environment variables.
5. Deploy and test health endpoint.
