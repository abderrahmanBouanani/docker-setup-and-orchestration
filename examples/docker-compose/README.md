# Docker Compose Examples

This directory contains ready-to-use Docker Compose configurations for common multi-container applications.

## Available Examples

### 1. Nginx + MySQL

**Location**: `nginx-mysql/`

A simple two-tier web stack demonstrating:
- Nginx web server
- MySQL database
- Custom networking
- Volume persistence

**Use Case**: Basic web application with database backend

[View Documentation](./nginx-mysql/README.md)

---

### 2. Web Stack with phpMyAdmin

**Location**: `web-phpmyadmin/`

Complete web development stack with:
- Nginx web server
- MySQL database
- phpMyAdmin for database management

**Use Case**: Full-featured web development environment with easy database access

[View Documentation](./web-phpmyadmin/README.md)

---

## Quick Start

Each example includes:
- `docker-compose.yml` - Service definitions
- `README.md` - Detailed documentation
- Configuration files (when needed)

### Basic Usage

```bash
# Navigate to example directory
cd nginx-mysql/

# Start services
docker-compose up -d

# Check status
docker-compose ps

# View logs
docker-compose logs -f

# Stop services
docker-compose down
```

## Common Commands

### Service Management

```bash
# Start services in background
docker-compose up -d

# Stop services (keep containers)
docker-compose stop

# Stop and remove containers
docker-compose down

# Restart services
docker-compose restart

# Restart specific service
docker-compose restart webserver
```

### Monitoring

```bash
# View service status
docker-compose ps

# View logs
docker-compose logs

# Follow logs in real-time
docker-compose logs -f

# View logs for specific service
docker-compose logs database

# View resource usage
docker-compose top
```

### Scaling

```bash
# Scale a service
docker-compose up -d --scale webserver=3

# Scale multiple services
docker-compose up -d --scale webserver=3 --scale worker=5
```

### Cleanup

```bash
# Stop and remove containers
docker-compose down

# Remove containers and volumes
docker-compose down -v

# Remove containers, volumes, and images
docker-compose down -v --rmi all
```

## Best Practices

### 1. Environment Variables

Use `.env` files for configuration:

```bash
# .env file
MYSQL_ROOT_PASSWORD=secure_password
MYSQL_DATABASE=myapp
```

Reference in `docker-compose.yml`:
```yaml
environment:
  MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
  MYSQL_DATABASE: ${MYSQL_DATABASE}
```

### 2. Named Volumes

Always use named volumes for data persistence:

```yaml
volumes:
  mysql-data:  # Named volume
```

### 3. Networks

Use custom networks for isolation:

```yaml
networks:
  frontend:
  backend:
```

### 4. Health Checks

Add health checks for reliability:

```yaml
healthcheck:
  test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
  interval: 30s
  timeout: 10s
  retries: 3
```

### 5. Resource Limits

Set limits to prevent resource exhaustion:

```yaml
deploy:
  resources:
    limits:
      cpus: '0.5'
      memory: 512M
    reservations:
      cpus: '0.25'
      memory: 256M
```

## Creating Your Own Example

### 1. Create Directory Structure

```bash
mkdir my-example
cd my-example
```

### 2. Create docker-compose.yml

```yaml
version: '3.8'

services:
  myservice:
    image: myapp:latest
    ports:
      - "8080:8080"
    environment:
      - KEY=value
    volumes:
      - data:/app/data
    networks:
      - mynetwork

networks:
  mynetwork:

volumes:
  data:
```

### 3. Add Documentation

Create `README.md` with:
- Description
- Prerequisites
- Usage instructions
- Access information
- Troubleshooting tips

### 4. Test Thoroughly

```bash
# Test startup
docker-compose up -d

# Test functionality
curl http://localhost:8080

# Test logs
docker-compose logs

# Test cleanup
docker-compose down -v
```

## Common Issues

### Port Already in Use

```bash
# Change port mapping in docker-compose.yml
ports:
  - "8081:80"  # Use different host port
```

### Volume Permission Issues

```bash
# Add user in service definition
user: "1000:1000"
```

### Network Conflicts

```bash
# Use specific subnet
networks:
  mynetwork:
    driver: bridge
    ipam:
      config:
        - subnet: 172.28.0.0/16
```

## Contributing

To contribute a new example:

1. Create a new directory with a descriptive name
2. Include `docker-compose.yml` and `README.md`
3. Test thoroughly
4. Document all configuration options
5. Add security notes for production use
6. Update this index

## Additional Resources

- [Docker Compose Documentation](https://docs.docker.com/compose/)
- [Compose File Reference](https://docs.docker.com/compose/compose-file/)
- [Docker Hub](https://hub.docker.com/) - Find images
- [Awesome Compose](https://github.com/docker/awesome-compose) - More examples

## Need Help?

- Check individual example READMEs
- Review the main [Installation Guide](../../01-docker-installation-guide.md)
- Search [Docker Forums](https://forums.docker.com/)
- Open an issue in this repository
