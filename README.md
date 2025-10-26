# MERN Stack Docker Application

This is a simple Todo application built with the MERN (MongoDB, Express.js, React, Node.js) stack and containerized using Docker.

## Project Structure

```
mern-docker-app/
├── backend/
│   ├── Dockerfile          # Backend container configuration
│   ├── package.json        # Backend dependencies
│   └── server.js          # Express server code
├── frontend/
│   ├── Dockerfile         # Frontend container configuration
│   ├── package.json       # Frontend dependencies
│   └── src/
│       └── App.jsx        # Main React component
└── docker-compose.yml     # Multi-container Docker configuration
```

## Prerequisites

- Docker
- Docker Compose

## Getting Started

1. Clone the repository
```bash
git clone <repository-url>
cd mern-docker-app
```

2. Build and run the containers
```bash
docker-compose up --build
```

This command will:
- Build the Docker images for frontend and backend services
- Pull the MongoDB image from Docker Hub
- Create and start all containers
- Set up the network between containers
- Mount the MongoDB volume for data persistence

## Accessing the Application

After running the containers, you can access:
- Frontend: http://localhost:3000
- Backend API: http://localhost:5000
- MongoDB: localhost:27017

## Docker Configuration Details

### Frontend Container
- Base image: Node.js 16 (build stage)
- Production image: Nginx Alpine
- Build process:
  1. Installs dependencies
  2. Builds the React application
  3. Serves static files using Nginx
- Port: 80

### Backend Container
- Base image: Node.js 16
- Features:
  - Express.js server
  - MongoDB connection
  - REST API endpoints
- Port: 5000

### MongoDB Container
- Latest MongoDB image
- Persistent data storage using Docker volumes
- Port: 27017

## Docker Commands Reference

### Basic Commands

1. Start the application
```bash
docker-compose up
```

2. Start in detached mode
```bash
docker-compose up -d
```

3. Stop the application
```bash
docker-compose down
```

4. View running containers
```bash
docker ps
```

### Logs and Debugging

1. View service logs
```bash
# All services
docker-compose logs

# Specific service
docker-compose logs frontend
docker-compose logs backend
docker-compose logs mongodb
```

2. Real-time logs
```bash
docker-compose logs -f
```

### Rebuilding Services

1. Rebuild all services
```bash
docker-compose up --build
```

2. Rebuild specific service
```bash
docker-compose up --build <service-name>
```

### Container Management

1. Stop containers
```bash
docker-compose stop
```

2. Start stopped containers
```bash
docker-compose start
```

3. Restart containers
```bash
docker-compose restart
```

4. Remove containers (preserves volumes)
```bash
docker-compose down
```

5. Remove everything including volumes
```bash
docker-compose down -v
```

## API Endpoints

The backend provides the following REST API endpoints:

- `GET /api/todos`: Fetch all todos
- `POST /api/todos`: Create a new todo
  - Body: `{ "text": "Todo text" }`

## Development Workflow

1. Make changes to frontend or backend code
2. Rebuild the containers:
```bash
docker-compose up --build
```
3. Docker will automatically handle hot-reloading for development

## Troubleshooting

1. **Container won't start**
   - Check logs: `docker-compose logs <service-name>`
   - Verify port availability
   - Ensure Docker daemon is running

2. **MongoDB connection issues**
   - Check if MongoDB container is running
   - Verify connection string in backend service
   - Check network connectivity between containers

3. **Frontend not updating**
   - Clear browser cache
   - Rebuild frontend container
   - Check nginx configuration

## Best Practices

1. **Development**
   - Use volume mounts for development
   - Enable hot-reloading
   - Keep containers lightweight

2. **Production**
   - Use multi-stage builds
   - Optimize Docker images
   - Implement proper logging
   - Set appropriate environment variables

## Environment Variables

The application uses the following environment variables:

### Backend
- `PORT`: Server port (default: 5000)
- `MONGODB_URI`: MongoDB connection string

### Frontend
- Backend API URL configured in the React application

## Security Considerations

1. Never commit sensitive information in Dockerfiles
2. Use environment variables for configurations
3. Implement proper CORS policies
4. Keep Docker images updated
5. Use specific version tags instead of 'latest'

## Future Improvements

1. Add user authentication
2. Implement proper error handling
3. Add test containers
4. Implement CI/CD pipeline
5. Add production configurations
6. Implement health checks

## Contributing

1. Fork the repository
2. Create your feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details.