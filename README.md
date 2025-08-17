# 🐳 Docker Node.js Application

A simple Node.js Express application containerized with Docker.

## 🚀 Features

- **Express.js** web server
- **Docker** containerization
- **Node.js 18** Alpine Linux base image
- **Port 8000** configuration
- **JSON API** endpoint

## 📋 Prerequisites

- Docker installed on your system
- Git for version control

## 🛠️ Installation & Setup

### 1. Clone the repository
```bash
git clone <your-github-repo-url>
cd <repository-name>
```

### 2. Build the Docker image
```bash
docker build -t dockk-app:latest .
```

### 3. Run the container
```bash
docker run -p 8000:8000 dockk-app:latest
```

## 🌐 Usage

Once the container is running, you can access the application:

- **Local URL**: http://localhost:8000
- **API Endpoint**: GET `/`
- **Response**: `{"message": "Docker is easy"}`

## 📁 Project Structure

```
src/
├── Dockerfile          # Docker configuration
├── package.json        # Node.js dependencies
├── index.js           # Express.js application
├── .gitignore         # Git ignore rules
└── README.md          # This file
```

## 🐳 Docker Commands

### Build Image
```bash
docker build -t your-app-name:tag .
```

### Run Container
```bash
docker run -p 8000:8000 your-app-name:tag
```

### Run in Background
```bash
docker run -d -p 8000:8000 your-app-name:tag
```

### Stop Container
```bash
docker stop <container-id>
```

### Remove Container
```bash
docker rm <container-id>
```

### Remove Image
```bash
docker rmi <image-name>
```

## 🔧 Development

### Modify the Application
1. Edit `index.js` to change the API response
2. Rebuild the Docker image: `docker build -t your-app-name:tag .`
3. Run the new container

### Add Dependencies
1. Add packages to `package.json`
2. Rebuild the Docker image
3. The `npm install` step will automatically install new dependencies

## 📝 API Documentation

| Method | Endpoint | Description | Response |
|--------|----------|-------------|----------|
| GET | `/` | Returns a welcome message | `{"message": "Docker is easy"}` |

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test with Docker
5. Submit a pull request

## 📄 License

This project is open source and available under the [ISC License](LICENSE).

## 🆘 Troubleshooting

### Container won't start
- Check if port 8000 is available
- Verify Docker is running
- Check container logs: `docker logs <container-id>`

### Build fails
- Ensure you're in the correct directory
- Check Dockerfile syntax
- Verify all files are present

### Port already in use
- Stop other containers using port 8000
- Use a different host port: `docker run -p 8001:8000 your-app-name:tag`

## 📞 Support

If you encounter any issues, please:
1. Check the troubleshooting section
2. Review Docker logs
3. Open an issue on GitHub

---

**Happy Dockerizing! 🐳✨**
