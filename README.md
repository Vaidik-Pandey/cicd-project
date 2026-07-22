## Tech Stack
- **Jenkins** — Pipeline automation
- **Docker** — Containerization
- **Nginx** — Web server inside container
- **GitHub** — Source code management

## Features
- Automatic build triggered on every GitHub push
- Docker image built fresh on every deployment
- Zero manual deployment steps
- App served on port 8081

## Pipeline Stages
1. **Clone** — Pull latest code from GitHub
2. **Build** — Create Docker image using Dockerfile
3. **Deploy** — Stop old container, run new one

## Screenshots
view screenshots folder

## How to Run Locally
```bash
docker build -t cicd-project:latest .
docker run -d --name cicd-project -p 8081:80 cicd-project:latest
```

## How to Set Up Pipeline
1. Install Jenkins and Docker on Ubuntu
2. Create Jenkins Pipeline job
3. Point to this GitHub repo
4. Click Build Now
5. App deploys automatically!
