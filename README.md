# Multi-Container Application with Docker & Docker Compose

Full-stack application deployment using Docker containerization, reducing image size by 40% through optimization.

## 🎯 Features

- **Multi-Container Architecture**: Frontend, backend, and database containers
- **Docker Compose Orchestration**: Single-command deployment
- **Optimized Images**: Reduced image size using Docker Scout recommendations
- **Persistent Storage**: Volume management for database persistence
- **Network Isolation**: Custom Docker networks for container communication

## 🛠️ Technologies

- Docker, Docker Compose, Docker Scout (Security & Optimization), Multi-stage builds

## 🚀 Quick Start

### Deployment
```bash
# Clone repository
git clone <repo-url>
cd docker-multicontainer-app

# Build and start all containers
docker-compose up -d

# View running containers
docker-compose ps

# View logs
docker-compose logs -f

# Stop containers
docker-compose down
```

## 📊 Results

- 📦 **40% reduction** in Docker image size (optimized with Docker Scout)
- ⚡ **Single-command deployment** using Docker Compose
- 🔒 **Isolated network** for secure container communication
- 💾 **Persistent data storage** with volume management

## 🔧 Architecture
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  Frontend   │────▶│   Backend   │────▶│  Database   │
│   (Port 80) │     │  (Port 5000)│     │ (Port 5432) │
└─────────────┘     └─────────────┘     └─────────────┘

## 📝 Key Learnings

- Multi-stage Docker builds for optimization
- Container orchestration with Docker Compose
- Docker networking and volume management
- Security scanning with Docker Scout

## Contact
For questions or feedback:

LinkedIn: https://www.linkedin.com/in/pavangupta29/
Email: pavangupta.devops2@gmail.com
GitHub: pavannn29
