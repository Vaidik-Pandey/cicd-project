# cicd-project

A simple CI/CD pipeline demo that builds a Docker image from a static web app and deploys it using Jenkins.

## Tech stack
- Jenkins (Pipeline)
- Docker
- Nginx (container runtime)
- Static HTML web app

## Project overview
This repo demonstrates an end-to-end CI/CD flow:
1. Clone source code
2. Build Docker image
3. Deploy container (stop/remove existing container and run the new one)

## Repository structure
- `Jenkinsfile` — CI/CD pipeline definition
- `Dockerfile` — builds a Docker image using `nginx:alpine`
- `index.html` — sample application content
- `nginx` container serves the site on port `8081` (host)

## How to build locally
```bash
docker build -t cicd-project:latest .
docker run -d --name cicd-project -p 8081:80 cicd-project:latest
