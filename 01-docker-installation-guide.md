# Docker Installation and Configuration Guide

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=flat-square&logo=ubuntu&logoColor=white)
![Docker Compose](https://img.shields.io/badge/Docker_Compose-2496ED?style=flat-square&logo=docker&logoColor=white)

**Author**: Abderrahman BOUANANI

A comprehensive guide to installing Docker, managing containers and images, and orchestrating multi-container applications with Docker Compose.

## 📑 Table of Contents

- [Introduction](#introduction)
- [Prerequisites](#prerequisites)
- [Part 1: Docker Installation](#part-1-docker-installation)
  - [Environment Preparation](#environment-preparation)
  - [Downloading Docker Packages](#downloading-docker-packages)
  - [Installing Docker CE](#installing-docker-ce)
  - [Starting and Enabling Docker](#starting-and-enabling-docker)
  - [Verifying Installation](#verifying-installation)
- [Part 2: Managing Images and Containers](#part-2-managing-images-and-containers)
  - [Loading Docker Images](#loading-docker-images)
  - [Saving Docker Images](#saving-docker-images)
  - [Listing Images](#listing-images)
  - [Container Operations](#container-operations)
  - [Container Monitoring](#container-monitoring)
- [Part 3: Deploying Hadoop in Docker](#part-3-deploying-hadoop-in-docker)
  - [Pulling Hadoop Image](#pulling-hadoop-image)
  - [Starting Hadoop Container](#starting-hadoop-container)
  - [Accessing Hadoop Web UI](#accessing-hadoop-web-ui)
  - [Running MapReduce Jobs](#running-mapreduce-jobs)
- [Part 4: Docker Compose](#part-4-docker-compose)
  - [Installing Docker Compose](#installing-docker-compose)
  - [First Compose Application](#first-compose-application)
  - [Multi-Container Applications](#multi-container-applications)
  - [Web Stack Deployment](#web-stack-deployment)
- [Best Practices](#best-practices)
- [Troubleshooting](#troubleshooting)
- [Conclusion](#conclusion)

## Introduction

Docker is a powerful containerization platform that allows you to package applications and their dependencies into isolated, portable containers. This guide will walk you through the complete process of setting up Docker on Ubuntu/Linux systems, managing containers and images, and deploying multi-container applications using Docker Compose.

### What You'll Learn

By the end of this guide, you will be able to:

- ✅ Install Docker CE on Ubuntu/Linux systems
- ✅ Manage Docker images (pull, save, load, list)
- ✅ Create, start, stop, and manage containers
- ✅ Install packages inside containers
- ✅ Monitor container resource usage and logs
- ✅ Deploy complex applications like Hadoop clusters
- ✅ Use Docker Compose for multi-container orchestration
- ✅ Deploy web stacks with Nginx, MySQL, and phpMyAdmin

### Benefits of Containerization

- **Isolation**: Applications run in isolated environments with their own dependencies
- **Portability**: Containers run consistently across different environments
- **Efficiency**: Containers share the host OS kernel, using fewer resources than VMs
- **Scalability**: Easy to scale applications horizontally
- **Version Control**: Images can be versioned and rolled back easily
- **Rapid Deployment**: Start containers in seconds, not minutes

## Prerequisites

Before starting, ensure you have:

- **Operating System**: Ubuntu 18.04+ or similar Debian-based Linux distribution
- **User Privileges**: Root or sudo access
- **System Requirements**:
  - 2GB+ RAM (4GB recommended)
  - 10GB+ free disk space
  - 64-bit processor
- **Network**: Internet connection for downloading packages
- **Basic Knowledge**: Familiarity with Linux command line

## Part 1: Docker Installation

### Environment Preparation

Docker requires root privileges for installation and initial configuration. Switch to the root user or use `sudo` for the following commands.

```bash
# Switch to root user (if needed)
sudo su
```

> **Note**: For production environments, it's recommended to add your user to the `docker` group instead of running Docker as root.

### Downloading Docker Packages

Docker CE (Community Edition) consists of three main packages:
1. **containerd.io** - Industry-standard container runtime
2. **docker-ce-cli** - Docker command-line interface
3. **docker-ce** - Docker engine

#### Method 1: Using APT Package Manager (Recommended)

Update your package index and install Docker:

```bash
# Update package index
apt-get update

# Install Docker and dependencies
apt-get install docker.io -y
```

#### Method 2: Manual Download from Docker Repository

For specific versions or manual installation:

```bash
# Download specific packages
curl -O https://download.docker.com/linux/ubuntu/dists/bionic/pool/stable/amd64/containerd.io_1.2.4-1_amd64.deb
curl -O https://download.docker.com/linux/ubuntu/dists/bionic/pool/stable/amd64/docker-ce-cli_18.09.3~3-0~ubuntu-bionic_amd64.deb
curl -O https://download.docker.com/linux/ubuntu/dists/bionic/pool/stable/amd64/docker-ce_18.09.3~3-0~ubuntu-bionic_amd64.deb
```

> **Tip**: Replace version numbers with the latest stable release. Check [Docker's download page](https://download.docker.com/linux/ubuntu/dists/) for available versions.

### Installing Docker CE

If you downloaded packages manually, install them in the correct order:

```bash
# Install containerd first
sudo dpkg -i containerd.io_1.2.4-1_amd64.deb

# Install Docker CLI
sudo dpkg -i docker-ce-cli_18.09.3~3-0~ubuntu-bionic_amd64.deb

# Install Docker Engine
sudo dpkg -i docker-ce_18.09.3~3-0~ubuntu-bionic_amd64.deb
```

> **Important**: Install packages in this order to satisfy dependencies correctly.

### Starting and Enabling Docker

Start the Docker service and enable it to start automatically on boot:

```bash
# Start Docker service
systemctl start docker

# Enable Docker to start on boot
systemctl enable docker
```

**Verify the service is running:**

```bash
systemctl status docker
```

Expected output:
```
● docker.service - Docker Application Container Engine
   Loaded: loaded (/lib/systemd/system/docker.service; enabled)
   Active: active (running) since...
```

### Verifying Installation

Test your Docker installation with the hello-world image:

```bash
docker run hello-world
```

**Expected output:**
```
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
...
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
This message shows that your installation appears to be working correctly.
```

This confirms:
- ✅ Docker daemon is running
- ✅ Docker CLI can communicate with the daemon
- ✅ Docker can download images from Docker Hub
- ✅ Docker can create and run containers

### Post-Installation Steps (Optional)

**Add your user to the docker group** to run Docker without sudo:

```bash
# Add current user to docker group
sudo usermod -aG docker $USER

# Log out and back in for changes to take effect
# Or run: newgrp docker
```

**Test without sudo:**

```bash
docker run hello-world
```

## Part 2: Managing Images and Containers

### Loading Docker Images

Docker images can be loaded from TAR archive files. This is useful for sharing images without using a registry.

#### Loading from TAR file

```bash
# Method 1: Using --input flag
docker load --input hello-world.tar

# Method 2: Using input redirection
docker load < hello-world.tar

# Method 3: For compressed archives
docker load < hello-world.tar.gz
```

**Verify the loaded image:**

```bash
docker images | grep hello-world
```

### Saving Docker Images

Export Docker images to TAR archives for backup or transfer:

```bash
# Method 1: Using output redirection
docker save hello-world > hello-world.tar

# Method 2: Using --output flag
docker save --output hello-world.tar hello-world

# Method 3: Specify tag explicitly
docker save -o hello-world.tar hello-world:latest

# Save multiple images
docker save -o images-backup.tar image1:latest image2:latest
```

**Check the archive size:**

```bash
ls -lh hello-world.tar
```

> **Tip**: Use compression to reduce archive size:
> ```bash
> docker save hello-world | gzip > hello-world.tar.gz
> ```

### Listing Images

View all locally available Docker images:

```bash
# List all images
docker images

# Alternative command
docker image ls
```

**Sample output:**
```
REPOSITORY          TAG       IMAGE ID       CREATED        SIZE
hello-world         latest    feb5d9fea6a5   2 years ago    13.3kB
debian              latest    c31fbeb964cc   2 weeks ago    124MB
nginx               latest    605c77e624dd   3 weeks ago    141MB
```

**Useful filtering options:**

```bash
# Show only image IDs
docker images -q

# Show dangling images (untagged)
docker images -f dangling=true

# Filter by name
docker images debian

# Show full image IDs
docker images --no-trunc
```

### Container Operations

#### Starting a Container

Launch a Debian container with an interactive terminal:

```bash
docker run -ti --name=debian debian /bin/bash
```

**Flag explanations:**
- `-t` : Allocate a pseudo-TTY (terminal)
- `-i` : Keep STDIN open (interactive mode)
- `--name=debian` : Assign a name to the container
- `debian` : Image name
- `/bin/bash` : Command to run inside the container

**You'll see a shell prompt like:**
```
root@container-id:/#
```

#### Installing Packages Inside Containers

Once inside the container, you can install software:

```bash
# Update package lists
apt update

# Install Python
apt install python3 -y

# Verify installation
python3 --version
```

#### Managing Container Lifecycle

**Exit the container** (keeps it running):
```bash
# Press Ctrl+P, then Ctrl+Q
```

**Exit and stop the container:**
```bash
exit
```

**Basic container management commands:**

```bash
# List running containers
docker ps

# List all containers (including stopped)
docker ps -a

# Start a stopped container
docker start debian

# Stop a running container
docker stop debian

# Restart a container
docker restart debian

# Attach to a running container
docker attach debian

# Remove a container
docker rm debian

# Remove a running container (force)
docker rm -f debian
```

#### Executing Commands in Running Containers

Run commands without attaching to the container:

```bash
# Execute a command
docker exec debian ls -la

# Open an interactive shell
docker exec -it debian /bin/bash

# Run as specific user
docker exec -u root debian whoami
```

### Container Monitoring

#### Real-time Resource Statistics

Monitor CPU, memory, network, and I/O usage:

```bash
# Monitor single container
docker stats debian

# Monitor all running containers
docker stats

# Display stats once (no stream)
docker stats --no-stream
```

**Sample output:**
```
CONTAINER ID   NAME     CPU %   MEM USAGE / LIMIT   MEM %   NET I/O       BLOCK I/O
a1b2c3d4e5f6   debian   0.50%   50MiB / 2GiB       2.44%   1.2kB / 0B    4MB / 0B
```

#### Viewing Container Logs

Access container logs for debugging and monitoring:

```bash
# View all logs
docker logs debian

# Follow logs in real-time
docker logs -f debian

# Show last 100 lines
docker logs --tail 100 debian

# Show logs with timestamps
docker logs -t debian

# Show logs since specific time
docker logs --since 2024-01-01T00:00:00 debian
```

#### Inspecting Containers

Get detailed information about a container:

```bash
# Full container inspection
docker inspect debian

# Get specific information (IP address)
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' debian

# Get container state
docker inspect -f '{{.State.Status}}' debian
```

## Part 3: Deploying Hadoop in Docker

Apache Hadoop is a framework for distributed storage and processing of large datasets. Docker makes it easy to deploy Hadoop clusters for development and testing.

### Pulling Hadoop Image

Download a pre-built Hadoop image from Docker Hub:

```bash
# Pull Hadoop NameNode image
docker pull bde2020/hadoop-namenode:2.0.0-hadoop3.2.1-java8
```

> **Note**: This image includes Hadoop 3.2.1 and Java 8. Check [BDE2020's Docker Hub](https://hub.docker.com/r/bde2020/hadoop-namenode) for other versions.

**Verify the download:**

```bash
docker images | grep hadoop
```

### Starting Hadoop Container

Launch the Hadoop NameNode container:

```bash
docker run -it --name hadoop-namenode \
  -p 9870:9870 \
  -p 8088:8088 \
  bde2020/hadoop-namenode:2.0.0-hadoop3.2.1-java8 \
  /bin/bash
```

**Port mappings:**
- `9870` : NameNode Web UI
- `8088` : ResourceManager Web UI

### Verifying Hadoop Services

Inside the container, check running Java processes:

```bash
# List Java processes
jps
```

**Expected output:**
```
123 NameNode
456 SecondaryNameNode
789 Jps
```

### Accessing Hadoop Web UI

#### Get Container IP Address

```bash
# Inside container
ifconfig eth0

# Or from host
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' hadoop-namenode
```

#### Access Web Interface

Open your browser and navigate to:
```
http://<container-ip>:9870
```

Or if you mapped ports:
```
http://localhost:9870
```

The NameNode UI provides:
- Cluster overview
- DataNode status
- File system browser
- Logs and metrics

### Running MapReduce Jobs

#### Prepare Input Data

```bash
# Create input directory in HDFS
hdfs dfs -mkdir -p /input

# Create sample text file
echo "Hello Docker Hadoop World" > sample.txt
echo "Docker containers are portable" >> sample.txt

# Upload to HDFS
hdfs dfs -put sample.txt /input/
```

#### Run WordCount Example

```bash
# Run MapReduce job
hadoop jar $HADOOP_HOME/share/hadoop/mapreduce/hadoop-mapreduce-examples-*.jar \
  wordcount /input /output
```

#### View Results

```bash
# List output files
hdfs dfs -ls /output

# View results
hdfs dfs -cat /output/part-r-00000
```

**Expected output:**
```
Docker    2
Hadoop    1
Hello     1
World     1
containers 1
are       1
portable  1
```

### Hadoop Best Practices

- **Data Persistence**: Use Docker volumes to persist HDFS data
  ```bash
  docker run -v hadoop-data:/hadoop/dfs/data ...
  ```
- **Multi-Node Cluster**: Use Docker Compose to orchestrate multiple Hadoop nodes
- **Resource Limits**: Set memory and CPU limits for containers
  ```bash
  docker run --memory="2g" --cpus="2" ...
  ```
- **Networking**: Create a custom Docker network for Hadoop nodes
  ```bash
  docker network create hadoop-network
  ```

## Part 4: Docker Compose

Docker Compose is a tool for defining and running multi-container Docker applications using YAML configuration files.

### Installing Docker Compose

#### Method 1: Using APT (Ubuntu/Debian)

```bash
# Install from repository
sudo apt update
sudo apt install docker-compose -y
```

#### Method 2: Manual Installation (Latest Version)

```bash
# Download latest release
sudo curl -L "https://github.com/docker/compose/releases/download/v2.24.0/docker-compose-$(uname -s)-$(uname -m)" \
  -o /usr/local/bin/docker-compose

# Make executable
sudo chmod +x /usr/local/bin/docker-compose

# Create symlink (optional)
sudo ln -s /usr/local/bin/docker-compose /usr/bin/docker-compose
```

**Verify installation:**

```bash
docker-compose --version
```

Expected output:
```
Docker Compose version v2.24.0
```

### First Compose Application

#### Create Project Directory

```bash
mkdir hello-world-compose
cd hello-world-compose
```

#### Create docker-compose.yml

```bash
nano docker-compose.yml
```

**Add the following content:**

```yaml
version: '3.8'

services:
  hello:
    image: hello-world
    container_name: hello-world-test
```

#### Run the Application

```bash
# Start services
docker-compose up

# Run in detached mode
docker-compose up -d
```

**Expected output:**
```
Creating network "hello-world-compose_default" with the default driver
Creating hello-world-test ... done
Attaching to hello-world-test
hello-world-test | Hello from Docker!
...
hello-world-test exited with code 0
```

#### Compose Commands

```bash
# View running services
docker-compose ps

# Stop services
docker-compose stop

# Stop and remove containers
docker-compose down

# View logs
docker-compose logs

# Restart services
docker-compose restart
```

### Multi-Container Applications

#### Nginx and MySQL Stack

Create a `docker-compose.yml` file:

```yaml
version: '3.8'

services:
  database:
    image: mysql:5.7
    container_name: mysql-db
    environment:
      MYSQL_ROOT_PASSWORD: secure_password
      MYSQL_DATABASE: myapp_db
      MYSQL_USER: appuser
      MYSQL_PASSWORD: appuser_password
    ports:
      - "3306:3306"
    volumes:
      - mysql-data:/var/lib/mysql
    networks:
      - app-network
    restart: unless-stopped

  webserver:
    image: nginx:latest
    container_name: nginx-web
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
      - ./html:/usr/share/nginx/html:ro
    depends_on:
      - database
    networks:
      - app-network
    restart: unless-stopped

networks:
  app-network:
    driver: bridge

volumes:
  mysql-data:
```

**Start the stack:**

```bash
docker-compose up -d
```

**Verify services:**

```bash
docker-compose ps
```

#### Connecting to MySQL

```bash
# Connect to MySQL container
docker exec -it mysql-db mysql -u root -p

# Or use docker-compose
docker-compose exec database mysql -u root -p
```

**Inside MySQL:**

```sql
-- Show databases
SHOW DATABASES;

-- Use database
USE myapp_db;

-- Create table
CREATE TABLE users (
  id INT AUTO_INCREMENT PRIMARY KEY,
  username VARCHAR(50),
  email VARCHAR(100)
);

-- Insert data
INSERT INTO users (username, email) VALUES ('john', 'john@example.com');

-- Query data
SELECT * FROM users;
```

### Web Stack Deployment

Deploy a complete web stack with Nginx, MySQL, and phpMyAdmin.

#### Create docker-compose.yml

```yaml
version: '3.8'

services:
  database:
    image: mysql:5.7
    container_name: mysql-server
    environment:
      MYSQL_ROOT_PASSWORD: rootpass123
      MYSQL_DATABASE: webapp
      MYSQL_USER: webuser
      MYSQL_PASSWORD: webpass123
    ports:
      - "3306:3306"
    volumes:
      - db-data:/var/lib/mysql
    networks:
      - webstack
    restart: always

  phpmyadmin:
    image: phpmyadmin/phpmyadmin:latest
    container_name: phpmyadmin
    environment:
      PMA_HOST: database
      PMA_PORT: 3306
      PMA_USER: root
      PMA_PASSWORD: rootpass123
      MYSQL_ROOT_PASSWORD: rootpass123
    ports:
      - "8080:80"
    depends_on:
      - database
    networks:
      - webstack
    restart: always

  webserver:
    image: nginx:alpine
    container_name: nginx-server
    ports:
      - "80:80"
    volumes:
      - ./html:/usr/share/nginx/html:ro
    depends_on:
      - database
      - phpmyadmin
    networks:
      - webstack
    restart: always

networks:
  webstack:
    driver: bridge

volumes:
  db-data:
```

#### Deploy the Stack

```bash
# Start all services
docker-compose up -d

# Check status
docker-compose ps

# View logs
docker-compose logs -f
```

#### Access Services

- **Nginx**: http://localhost
- **phpMyAdmin**: http://localhost:8080
  - Username: `root`
  - Password: `rootpass123`

#### Managing the Stack

```bash
# Stop all services
docker-compose stop

# Start services
docker-compose start

# Restart specific service
docker-compose restart webserver

# View resource usage
docker-compose top

# Remove stack (keeps volumes)
docker-compose down

# Remove stack and volumes
docker-compose down -v
```

### Docker Compose Best Practices

1. **Use Environment Files**
   ```bash
   # Create .env file
   echo "MYSQL_ROOT_PASSWORD=secret" > .env
   ```
   
   ```yaml
   # Reference in docker-compose.yml
   environment:
     MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
   ```

2. **Health Checks**
   ```yaml
   healthcheck:
     test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
     interval: 30s
     timeout: 10s
     retries: 3
   ```

3. **Resource Limits**
   ```yaml
   deploy:
     resources:
       limits:
         cpus: '0.5'
         memory: 512M
   ```

4. **Named Volumes for Persistence**
   ```yaml
   volumes:
     - mysql-data:/var/lib/mysql  # Named volume
     - ./backups:/backups          # Bind mount
   ```

5. **Custom Networks**
   ```yaml
   networks:
     frontend:
       driver: bridge
     backend:
       driver: bridge
       internal: true  # No external access
   ```

## Best Practices

### Security

1. **Don't Run as Root**
   ```dockerfile
   USER nonroot:nonroot
   ```

2. **Use Secrets for Sensitive Data**
   ```yaml
   secrets:
     db_password:
       file: ./secrets/db_password.txt
   ```

3. **Scan Images for Vulnerabilities**
   ```bash
   docker scan image-name:tag
   ```

4. **Keep Images Updated**
   ```bash
   docker-compose pull
   docker-compose up -d
   ```

### Performance

1. **Use Multi-Stage Builds** to reduce image size
2. **Leverage Build Cache** by ordering Dockerfile instructions properly
3. **Use .dockerignore** to exclude unnecessary files
4. **Clean Up Regularly**
   ```bash
   # Remove unused images
   docker image prune -a
   
   # Remove unused volumes
   docker volume prune
   
   # Remove unused networks
   docker network prune
   
   # System-wide cleanup
   docker system prune -a --volumes
   ```

### Maintainability

1. **Use Specific Image Tags** instead of `latest`
   ```yaml
   image: nginx:1.25-alpine
   ```

2. **Document Your Setup** with README files
3. **Version Control** your docker-compose.yml files
4. **Use Labels** for organization
   ```yaml
   labels:
     com.example.description: "Web application"
     com.example.version: "1.0"
   ```

## Troubleshooting

### Common Issues

#### Docker Daemon Not Running

```bash
# Start Docker service
sudo systemctl start docker

# Enable on boot
sudo systemctl enable docker
```

#### Permission Denied

```bash
# Add user to docker group
sudo usermod -aG docker $USER

# Log out and back in, or:
newgrp docker
```

#### Container Won't Start

```bash
# Check logs
docker logs container-name

# Inspect container
docker inspect container-name

# Check resource constraints
docker stats container-name
```

#### Port Already in Use

```bash
# Find process using port
sudo lsof -i :80

# Kill process or use different port
docker run -p 8080:80 ...
```

#### Image Pull Failures

```bash
# Check Docker Hub status
docker info

# Try different registry mirror
docker pull gcr.io/image-name

# Check network connectivity
ping hub.docker.com
```

### Debugging Tips

1. **Interactive Shell Access**
   ```bash
   docker exec -it container-name /bin/bash
   ```

2. **Check Container Processes**
   ```bash
   docker top container-name
   ```

3. **View Resource Usage**
   ```bash
   docker stats --no-stream
   ```

4. **Inspect Networks**
   ```bash
   docker network inspect bridge
   ```

5. **Check Disk Usage**
   ```bash
   docker system df
   ```

## Conclusion

Congratulations! You've completed the Docker Installation and Configuration guide. You now have the skills to:

### Core Competencies Achieved

✅ **Installation & Setup**
- Install Docker CE on Ubuntu/Linux systems
- Configure Docker service and enable automatic startup
- Manage user permissions for Docker access

✅ **Image Management**
- Pull images from Docker Hub
- Save and load images from TAR archives
- List and inspect available images

✅ **Container Operations**
- Create and run containers
- Install packages inside containers
- Manage container lifecycle (start, stop, restart, remove)
- Monitor container resources and logs

✅ **Application Deployment**
- Deploy complex applications like Hadoop clusters
- Access container services via web interfaces
- Execute distributed computing jobs

✅ **Multi-Container Orchestration**
- Install and use Docker Compose
- Define multi-container applications with YAML
- Deploy complete web stacks (Nginx, MySQL, phpMyAdmin)
- Manage service dependencies and networks

### Next Steps

Ready to advance your Docker skills? Continue with:

📘 **[Guide 2: Docker Orchestration with Machine and Swarm](./02-docker-orchestration-guide.md)**

Topics covered:
- Docker Machine for VM provisioning
- Docker Swarm cluster creation
- Multi-node container orchestration
- Service scaling and load balancing
- High availability strategies

### Additional Resources

- **Official Documentation**: [docs.docker.com](https://docs.docker.com/)
- **Docker Hub**: [hub.docker.com](https://hub.docker.com/)
- **Docker Compose Reference**: [docs.docker.com/compose/](https://docs.docker.com/compose/)
- **Community Forums**: [forums.docker.com](https://forums.docker.com/)
- **Docker Blog**: [docker.com/blog](https://www.docker.com/blog/)

### Keep Practicing

The best way to master Docker is through hands-on practice. Try:
- Containerizing your own applications
- Creating custom Dockerfiles
- Deploying microservices architectures
- Experimenting with different networking modes
- Implementing CI/CD pipelines with Docker

Happy containerizing! 🐳
