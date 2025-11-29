# Docker Orchestration with Machine and Swarm

![Docker Machine](https://img.shields.io/badge/Docker_Machine-2496ED?style=flat-square&logo=docker&logoColor=white)
![Docker Swarm](https://img.shields.io/badge/Docker_Swarm-2496ED?style=flat-square&logo=docker&logoColor=white)
![VirtualBox](https://img.shields.io/badge/VirtualBox-183A61?style=flat-square&logo=virtualbox&logoColor=white)

**Author**: Abderrahman BOUANANI

An advanced guide to Docker orchestration using Docker Machine for VM provisioning and Docker Swarm for multi-node cluster management.

## 📑 Table of Contents

- [Introduction](#introduction)
- [Prerequisites](#prerequisites)
- [Part 1: Docker Machine](#part-1-docker-machine)
  - [Understanding Cluster Architecture](#understanding-cluster-architecture)
  - [Installing Docker Machine](#installing-docker-machine)
  - [Creating Docker Virtual Machines](#creating-docker-virtual-machines)
  - [Configuring Environment Variables](#configuring-environment-variables)
  - [Managing Virtual Machines](#managing-virtual-machines)
  - [SSH Access to Docker VMs](#ssh-access-to-docker-vms)
  - [Advanced VM Configuration](#advanced-vm-configuration)
- [Part 2: Docker Swarm](#part-2-docker-swarm)
  - [Introduction to Docker Swarm](#introduction-to-docker-swarm)
  - [Creating Swarm Nodes](#creating-swarm-nodes)
  - [Initializing the Swarm](#initializing-the-swarm)
  - [Managing Nodes](#managing-nodes)
  - [Deploying Services](#deploying-services)
  - [Service Scaling and Updates](#service-scaling-and-updates)
  - [Load Balancing and Networking](#load-balancing-and-networking)
- [Best Practices](#best-practices)
- [Troubleshooting](#troubleshooting)
- [Conclusion](#conclusion)

## Introduction

As applications grow in complexity and scale, managing multiple Docker hosts becomes essential. This guide introduces two powerful tools for orchestrating containerized applications across multiple machines:

- **Docker Machine**: Provision and manage Docker hosts on virtual machines
- **Docker Swarm**: Native clustering and orchestration for Docker containers

### What You'll Learn

By the end of this guide, you will be able to:

- ✅ Install and configure Docker Machine on Windows, macOS, and Linux
- ✅ Provision Docker-enabled virtual machines with custom configurations
- ✅ Manage multiple Docker hosts from a single command-line interface
- ✅ Initialize and configure Docker Swarm clusters
- ✅ Deploy services across multiple nodes
- ✅ Implement high availability with manager and worker nodes
- ✅ Scale services dynamically across the cluster
- ✅ Configure load balancing and service discovery

### Use Cases

**Docker Machine**:
- Provision Docker hosts on local VMs or cloud providers
- Create isolated development environments
- Test multi-host Docker deployments locally
- Manage remote Docker hosts uniformly

**Docker Swarm**:
- Deploy production applications with high availability
- Scale applications horizontally across multiple nodes
- Implement rolling updates with zero downtime
- Achieve fault tolerance and automatic failover
- Simplify microservices orchestration

## Prerequisites

Before starting, ensure you have:

### System Requirements

- **Operating System**: 
  - Windows 10/11 with PowerShell 5.1+
  - macOS 10.12+
  - Linux (Ubuntu 18.04+, CentOS 7+, etc.)
- **Memory**: 8GB RAM minimum (16GB recommended)
- **Disk Space**: 30GB+ free space
- **Processor**: 64-bit with virtualization support
- **Virtualization**: 
  - Windows: Hyper-V or VirtualBox
  - macOS: VirtualBox or native hypervisor
  - Linux: VirtualBox or KVM

### Software Prerequisites

1. **Docker Desktop** (Windows/macOS) or **Docker Engine** (Linux)
   - Verify: `docker --version`
   
2. **VirtualBox** (recommended for cross-platform compatibility)
   - Download from: https://www.virtualbox.org/
   - Version 6.1+ recommended

3. **Command-line Tools**:
   - Windows: PowerShell 5.1+ or Command Prompt
   - macOS/Linux: Bash or Zsh

### Knowledge Prerequisites

- Completion of [Guide 1: Docker Installation](./01-docker-installation-guide.md)
- Understanding of Docker images and containers
- Basic networking concepts (IP addresses, ports)
- Familiarity with YAML syntax
- Basic command-line proficiency

## Part 1: Docker Machine

Docker Machine is a tool that lets you install Docker Engine on virtual hosts and manage them with `docker-machine` commands. It's particularly useful for creating Docker hosts on local VMs, cloud providers, or your own data center.

### Understanding Cluster Architecture

Before diving into Docker Machine, it's important to understand cluster architecture:

#### Cluster Components

A Docker cluster typically consists of:

1. **Manager Nodes**
   - Orchestrate and manage the cluster
   - Maintain cluster state
   - Schedule services
   - Serve Swarm API endpoints
   - Recommended: 3 or 5 managers for high availability

2. **Worker Nodes**
   - Execute containerized applications
   - Report status to manager nodes
   - Can be promoted to managers if needed
   - Scale horizontally based on workload

#### Communication

- **Swarm Port (2377/tcp)**: Manager-to-manager and manager-to-worker communication
- **Container Network Discovery (7946/tcp/udp)**: Inter-node communication
- **Overlay Network (4789/udp)**: Container traffic across nodes

### Installing Docker Machine

Docker Machine installation varies by operating system. Follow the instructions for your platform.

#### Windows Installation

**Method 1: Using PowerShell (Recommended)**

```powershell
# Create bin directory if it doesn't exist
New-Item -Path "$env:USERPROFILE\bin" -ItemType Directory -Force

# Download Docker Machine v0.16.2
Invoke-WebRequest `
  -Uri "https://github.com/docker/machine/releases/download/v0.16.2/docker-machine-windows-x86_64.exe" `
  -OutFile "$env:USERPROFILE\bin\docker-machine.exe"

# Add to PATH for current session
$env:Path += ";$env:USERPROFILE\bin"

# Add to PATH permanently
[Environment]::SetEnvironmentVariable(
  "Path",
  [Environment]::GetEnvironmentVariable("Path", "User") + ";$env:USERPROFILE\bin",
  "User"
)

# Verify installation
docker-machine version
```

**Method 2: Using Command Prompt**

```cmd
REM Create bin directory
mkdir "%USERPROFILE%\bin"

REM Download Docker Machine
curl -L https://github.com/docker/machine/releases/download/v0.16.2/docker-machine-windows-x86_64.exe -o "%USERPROFILE%\bin\docker-machine.exe"

REM Add to PATH
set PATH=%PATH%;%USERPROFILE%\bin

REM Verify installation
docker-machine version
```

#### macOS Installation

```bash
# Download Docker Machine
curl -L https://github.com/docker/machine/releases/download/v0.16.2/docker-machine-$(uname -s)-$(uname -m) \
  -o /usr/local/bin/docker-machine

# Make executable
chmod +x /usr/local/bin/docker-machine

# Verify installation
docker-machine version
```

#### Linux Installation

```bash
# Download Docker Machine
curl -L https://github.com/docker/machine/releases/download/v0.16.2/docker-machine-$(uname -s)-$(uname -m) \
  -o /tmp/docker-machine

# Install to /usr/local/bin
sudo install /tmp/docker-machine /usr/local/bin/docker-machine

# Verify installation
docker-machine version
```

**Expected output:**
```
docker-machine version 0.16.2, build bd45ab13
```

### Creating Docker Virtual Machines

With Docker Machine installed, you can now create Docker-enabled virtual machines.

#### Basic VM Creation

Create a simple Docker VM with default settings:

```bash
# Create VM with VirtualBox driver
docker-machine create -d virtualbox my-docker-vm
```

The creation process will:
1. Download Boot2Docker ISO (lightweight Linux distribution)
2. Create a VirtualBox VM
3. Install Docker Engine
4. Configure SSH keys
5. Generate TLS certificates

**Expected output:**
```
Running pre-create checks...
Creating machine...
(my-docker-vm) Downloading Boot2Docker ISO...
(my-docker-vm) Creating VirtualBox VM...
(my-docker-vm) Starting the VM...
(my-docker-vm) Waiting for an IP...
Waiting for machine to be running, this may take a few minutes...
Machine is running, waiting for SSH to be available...
Detecting operating system of created instance...
Provisioning with boot2docker...
Copying certs to the local machine directory...
Copying certs to the remote machine...
Setting Docker configuration on the remote daemon...
Checking connection to Docker...
Docker is up and running!
```

#### Custom VM Configuration

Create VMs with specific resource allocations:

```bash
# VM with 4GB RAM and 30GB disk
docker-machine create -d virtualbox \
  --virtualbox-memory "4096" \
  --virtualbox-disk-size "30000" \
  --virtualbox-cpu-count "2" \
  production-vm
```

**Configuration Options:**

| Option | Description | Default |
|--------|-------------|---------|
| `--virtualbox-memory` | RAM in MB | 1024 |
| `--virtualbox-disk-size` | Disk size in MB | 20000 |
| `--virtualbox-cpu-count` | Number of CPUs | 1 |
| `--virtualbox-no-share` | Disable shared folders | false |
| `--virtualbox-host-dns-resolver` | Use host DNS | false |

#### Creating Multiple VMs

Create a cluster of Docker VMs:

```bash
# Create manager node
docker-machine create -d virtualbox \
  --virtualbox-memory "2048" \
  --virtualbox-cpu-count "2" \
  manager

# Create worker nodes
docker-machine create -d virtualbox worker1
docker-machine create -d virtualbox worker2
```

### Configuring Environment Variables

To communicate with a specific Docker VM, configure your shell environment.

#### View Environment Variables

```bash
# Display environment variables for a VM
docker-machine env my-docker-vm
```

**Output (Windows PowerShell):**
```powershell
$Env:DOCKER_TLS_VERIFY = "1"
$Env:DOCKER_HOST = "tcp://192.168.99.100:2376"
$Env:DOCKER_CERT_PATH = "C:\Users\YourUser\.docker\machine\machines\my-docker-vm"
$Env:DOCKER_MACHINE_NAME = "my-docker-vm"
$Env:COMPOSE_CONVERT_WINDOWS_PATHS = "true"
# Run this command to configure your shell:
# & docker-machine env my-docker-vm | Invoke-Expression
```

#### Apply Configuration

**Windows PowerShell:**
```powershell
docker-machine env my-docker-vm --shell powershell | Invoke-Expression
```

**Windows CMD:**
```cmd
@FOR /f "tokens=*" %i IN ('docker-machine env my-docker-vm') DO @%i
```

**macOS/Linux (Bash):**
```bash
eval $(docker-machine env my-docker-vm)
```

**Verify Active Machine:**
```bash
docker-machine active
```

#### Switch Between VMs

```bash
# Configure for manager VM
eval $(docker-machine env manager)

# Verify
docker-machine active  # Should show: manager

# Configure for worker VM
eval $(docker-machine env worker1)

# Verify
docker-machine active  # Should show: worker1
```

#### Reset to Local Docker

```bash
# Windows PowerShell
docker-machine env -u | Invoke-Expression

# macOS/Linux
eval $(docker-machine env -u)
```

### Managing Virtual Machines

Docker Machine provides comprehensive VM management commands.

#### List All VMs

```bash
docker-machine ls
```

**Sample output:**
```
NAME        ACTIVE   DRIVER       STATE     URL                         SWARM   DOCKER      ERRORS
manager     *        virtualbox   Running   tcp://192.168.99.100:2376           v20.10.21
worker1     -        virtualbox   Running   tcp://192.168.99.101:2376           v20.10.21
worker2     -        virtualbox   Stopped                                       Unknown
```

**Column explanations:**
- `ACTIVE`: Asterisk (*) indicates current active machine
- `STATE`: Running, Stopped, or Error
- `URL`: Docker daemon endpoint
- `DOCKER`: Docker Engine version

#### VM Lifecycle Commands

```bash
# Start a stopped VM
docker-machine start my-docker-vm

# Stop a running VM
docker-machine stop my-docker-vm

# Restart a VM
docker-machine restart my-docker-vm

# Remove a VM (deletes the VM entirely)
docker-machine rm my-docker-vm

# Remove multiple VMs
docker-machine rm -f worker1 worker2
```

#### VM Information

```bash
# Get IP address
docker-machine ip my-docker-vm

# Inspect VM details (JSON format)
docker-machine inspect my-docker-vm

# View VM URL
docker-machine url my-docker-vm

# Check VM status
docker-machine status my-docker-vm
```

#### Regenerate Certificates

If you encounter TLS certificate errors:

```bash
docker-machine regenerate-certs my-docker-vm
```

### SSH Access to Docker VMs

Access VM shells directly for debugging and configuration.

#### Connect via SSH

```bash
# Connect to VM
docker-machine ssh my-docker-vm
```

**Inside the VM:**
```bash
# Check Docker status
docker ps

# View system info
docker info

# Check resources
free -m
df -h

# Exit
exit
```

#### Execute Commands Remotely

Run commands without entering the VM:

```bash
# Run single command
docker-machine ssh my-docker-vm "docker ps"

# Run multiple commands
docker-machine ssh my-docker-vm "
  docker images
  docker ps -a
  df -h
"

# Check Docker version
docker-machine ssh my-docker-vm docker version
```

#### Copy Files To/From VMs

```bash
# Copy file to VM
docker-machine scp ./local-file.txt my-docker-vm:/tmp/

# Copy file from VM
docker-machine scp my-docker-vm:/tmp/remote-file.txt ./

# Copy directory recursively
docker-machine scp -r ./local-dir my-docker-vm:/tmp/
```

### Advanced VM Configuration

#### Custom Network Configuration

Assign a static IP to a VM:

```bash
# Create VM
docker-machine create -d virtualbox my-vm

# Configure static IP
echo "ifconfig eth1 192.168.99.150 netmask 255.255.255.0 broadcast 192.168.99.255 up" | \
  docker-machine ssh my-vm sudo tee /var/lib/boot2docker/bootsync.sh > /dev/null

# Apply configuration
docker-machine restart my-vm
docker-machine regenerate-certs my-vm
```

#### Port Forwarding

Forward ports from host to VM:

```bash
# Stop VM
docker-machine stop my-vm

# Configure port forwarding (VirtualBox)
VBoxManage modifyvm "my-vm" --natpf1 "web,tcp,,8080,,80"
VBoxManage modifyvm "my-vm" --natpf1 "https,tcp,,8443,,443"

# Start VM
docker-machine start my-vm
```

#### Shared Folders

Mount host directories in VMs:

```bash
# Create shared folder
VBoxManage sharedfolder add "my-vm" \
  --name "projects" \
  --hostpath "/path/to/projects" \
  --automount

# Mount inside VM
docker-machine ssh my-vm "
  sudo mkdir -p /mnt/projects
  sudo mount -t vboxsf projects /mnt/projects
"
```

#### Resource Limits

Modify VM resources after creation:

```bash
# Stop VM
docker-machine stop my-vm

# Increase memory to 4GB
VBoxManage modifyvm "my-vm" --memory 4096

# Increase CPUs to 4
VBoxManage modifyvm "my-vm" --cpus 4

# Start VM
docker-machine start my-vm
```

## Part 2: Docker Swarm

Docker Swarm is Docker's native clustering and orchestration solution. It turns a pool of Docker hosts into a single, virtual host.

### Introduction to Docker Swarm

#### Key Features

- **Native Integration**: Built into Docker Engine (no separate installation)
- **Declarative Service Model**: Define desired state, Swarm maintains it
- **Scaling**: Scale services up or down with a single command
- **Load Balancing**: Automatic load distribution across nodes
- **Service Discovery**: Built-in DNS for service-to-service communication
- **Rolling Updates**: Update services with zero downtime
- **Security**: TLS mutual authentication and encryption
- **Multi-Host Networking**: Overlay networks span multiple hosts

#### Swarm vs. Other Orchestrators

| Feature | Docker Swarm | Kubernetes |
|---------|--------------|------------|
| Learning Curve | Easy | Steep |
| Setup Complexity | Simple | Complex |
| Docker Integration | Native | Via CRI |
| Use Case | Small to medium | Enterprise-scale |
| Community | Good | Excellent |

### Creating Swarm Nodes

Create virtual machines that will form your Swarm cluster.

#### Provision Manager and Worker Nodes

```bash
# Create manager node
docker-machine create -d virtualbox \
  --virtualbox-memory "2048" \
  --virtualbox-cpu-count "2" \
  manager

# Create worker nodes
docker-machine create -d virtualbox \
  --virtualbox-memory "1024" \
  worker1

docker-machine create -d virtualbox \
  --virtualbox-memory "1024" \
  worker2
```

#### Verify Node Creation

```bash
docker-machine ls
```

**Expected output:**
```
NAME      ACTIVE   DRIVER       STATE     URL                         SWARM   DOCKER
manager   -        virtualbox   Running   tcp://192.168.99.100:2376           v20.10.21
worker1   -        virtualbox   Running   tcp://192.168.99.101:2376           v20.10.21
worker2   -        virtualbox   Running   tcp://192.168.99.102:2376           v20.10.21
```

#### Get Node IP Addresses

```bash
# Get manager IP
docker-machine ip manager

# Get worker IPs
docker-machine ip worker1
docker-machine ip worker2
```

### Initializing the Swarm

#### Initialize Swarm on Manager

Get the manager's IP address and initialize:

```bash
# Get manager IP
MANAGER_IP=$(docker-machine ip manager)

# Initialize Swarm
docker-machine ssh manager "docker swarm init --advertise-addr $MANAGER_IP"
```

**Expected output:**
```
Swarm initialized: current node (abc123...) is now a manager.

To add a worker to this swarm, run the following command:

    docker swarm join --token SWMTKN-1-xxxxxxxxxxxxxxxxxxxxx 192.168.99.100:2377

To add a manager to this swarm, run 'docker swarm join-token manager' and follow the instructions.
```

> **Important**: Save the join token! You'll need it to add workers.

#### Retrieve Join Tokens

If you lose the join token:

```bash
# Get worker join token
docker-machine ssh manager "docker swarm join-token worker"

# Get manager join token
docker-machine ssh manager "docker swarm join-token manager"
```

#### Add Workers to Swarm

Use the join token from the initialization output:

```bash
# Join worker1
docker-machine ssh worker1 "docker swarm join \
  --token SWMTKN-1-xxxxxxxxxxxxxxxxxxxxx \
  192.168.99.100:2377"

# Join worker2
docker-machine ssh worker2 "docker swarm join \
  --token SWMTKN-1-xxxxxxxxxxxxxxxxxxxxx \
  192.168.99.100:2377"
```

**Expected output:**
```
This node joined a swarm as a worker.
```

### Managing Nodes

#### List Swarm Nodes

Configure your environment to point to the manager:

```bash
# Configure shell
eval $(docker-machine env manager)

# List nodes
docker node ls
```

**Sample output:**
```
ID                            HOSTNAME   STATUS    AVAILABILITY   MANAGER STATUS   ENGINE VERSION
abc123... *                   manager    Ready     Active         Leader           20.10.21
def456...                     worker1    Ready     Active                          20.10.21
ghi789...                     worker2    Ready     Active                          20.10.21
```

**Column explanations:**
- `*`: Current node
- `MANAGER STATUS`: Leader, Reachable, or empty (worker)
- `AVAILABILITY`: Active, Pause, or Drain
- `STATUS`: Ready, Down, or Unknown

#### Inspect Node Details

```bash
# Inspect specific node
docker node inspect manager

# Get node IP address
docker node inspect manager --format '{{.Status.Addr}}'

# Get node state
docker node inspect worker1 --format '{{.Status.State}}'
```

#### Update Node Availability

Control which nodes can run tasks:

```bash
# Drain a node (remove running tasks)
docker node update --availability drain worker1

# Pause a node (no new tasks, keep existing)
docker node update --availability pause worker2

# Activate a node
docker node update --availability active worker1
```

#### Promote/Demote Nodes

```bash
# Promote worker to manager
docker node promote worker1

# Demote manager to worker
docker node demote worker1
```

#### Remove Nodes

```bash
# On worker node, leave swarm
docker-machine ssh worker2 "docker swarm leave"

# On manager, remove node
docker node rm worker2

# Force remove (if node is down)
docker node rm --force worker2
```

### Deploying Services

Services are the fundamental unit of deployment in Swarm.

#### Create a Simple Service

```bash
# Deploy nginx service
docker service create \
  --name web-server \
  --replicas 3 \
  --publish published=8080,target=80 \
  nginx:alpine
```

**Flags explained:**
- `--name`: Service name
- `--replicas`: Number of task instances
- `--publish`: Map host port to container port
- `nginx:alpine`: Docker image to use

#### List Services

```bash
# List all services
docker service ls
```

**Sample output:**
```
ID             NAME         MODE         REPLICAS   IMAGE          PORTS
abc123...      web-server   replicated   3/3        nginx:alpine   *:8080->80/tcp
```

#### Inspect Service

```bash
# Detailed service information
docker service inspect web-server

# Human-readable output
docker service inspect --pretty web-server

# Get service replicas
docker service inspect web-server --format='{{.Spec.Mode.Replicated.Replicas}}'
```

#### List Service Tasks

```bash
# Show tasks (containers) for a service
docker service ps web-server
```

**Sample output:**
```
ID             NAME           IMAGE          NODE      DESIRED STATE   CURRENT STATE
abc123...      web-server.1   nginx:alpine   manager   Running         Running 2 minutes ago
def456...      web-server.2   nginx:alpine   worker1   Running         Running 2 minutes ago
ghi789...      web-server.3   nginx:alpine   worker2   Running         Running 2 minutes ago
```

#### Service Deployment Modes

**Replicated Mode** (default): Specified number of replicas distributed across nodes

```bash
docker service create \
  --name apache-web \
  --replicas 5 \
  --publish 8081:80 \
  httpd:alpine
```

**Global Mode**: One task per node

```bash
docker service create \
  --name monitoring-agent \
  --mode global \
  --publish 9090:9090 \
  prom/prometheus
```

#### Accessing Services

Services are accessible from any node in the Swarm:

```bash
# Get any node IP
NODE_IP=$(docker-machine ip manager)

# Access service
curl http://$NODE_IP:8080
```

Or open in browser:
```
http://192.168.99.100:8080
```

### Service Scaling and Updates

#### Scale Services

```bash
# Scale up
docker service scale web-server=10

# Scale multiple services
docker service scale web-server=10 apache-web=3

# Scale down
docker service scale web-server=2
```

**Monitor scaling:**
```bash
watch docker service ps web-server
```

#### Update Services

**Update image:**
```bash
docker service update --image nginx:latest web-server
```

**Update configuration:**
```bash
# Change published port
docker service update --publish-rm 8080 web-server
docker service update --publish-add 9090:80 web-server

# Update replicas
docker service update --replicas 5 web-server

# Update environment variables
docker service update --env-add KEY=value web-server
```

**Rolling updates:**
```bash
# Update with controlled rollout
docker service update \
  --image nginx:1.25-alpine \
  --update-parallelism 2 \
  --update-delay 10s \
  web-server
```

**Rollback:**
```bash
docker service rollback web-server
```

#### Service Constraints

Deploy services to specific nodes:

```bash
# Deploy only to workers
docker service create \
  --name backend \
  --constraint 'node.role==worker' \
  --replicas 3 \
  myapp:latest

# Deploy to nodes with specific labels
docker service create \
  --name database \
  --constraint 'node.labels.disk==ssd' \
  --replicas 1 \
  postgres:14
```

**Add labels to nodes:**
```bash
docker node update --label-add disk=ssd worker1
```

#### Service Logs

```bash
# View service logs
docker service logs web-server

# Follow logs
docker service logs -f web-server

# Last 100 lines
docker service logs --tail 100 web-server

# Logs with timestamps
docker service logs -t web-server
```

#### Remove Services

```bash
# Remove single service
docker service rm web-server

# Remove multiple services
docker service rm web-server apache-web monitoring-agent
```

### Load Balancing and Networking

#### Ingress Load Balancing

Swarm includes built-in load balancing:

```bash
# Create service with published port
docker service create \
  --name load-balanced-app \
  --replicas 5 \
  --publish 8080:80 \
  nginx:alpine
```

Requests to `any-node-ip:8080` are distributed across all replicas.

#### Overlay Networks

Create networks that span multiple hosts:

```bash
# Create overlay network
docker network create \
  --driver overlay \
  --attachable \
  my-overlay-network

# Deploy service on overlay network
docker service create \
  --name app \
  --network my-overlay-network \
  --replicas 3 \
  myapp:latest
```

#### Service Discovery

Services can communicate by name:

```bash
# Create backend service
docker service create \
  --name backend \
  --network my-overlay-network \
  backend:latest

# Create frontend service
docker service create \
  --name frontend \
  --network my-overlay-network \
  --env BACKEND_URL=http://backend:8080 \
  frontend:latest
```

Frontend can reach backend at `http://backend:8080`.

#### Network Inspection

```bash
# List networks
docker network ls

# Inspect network
docker network inspect my-overlay-network

# List services on network
docker network inspect my-overlay-network \
  --format '{{range .Containers}}{{.Name}} {{end}}'
```

## Best Practices

### High Availability

1. **Use Odd Number of Managers**
   ```
   1 manager: No fault tolerance (development only)
   3 managers: Tolerates 1 failure
   5 managers: Tolerates 2 failures
   7 managers: Tolerates 3 failures (rarely needed)
   ```

2. **Distribute Managers Across Availability Zones**

3. **Monitor Manager Health**
   ```bash
   docker node ls --filter role=manager
   ```

### Security

1. **Enable Autolock**
   ```bash
   docker swarm update --autolock=true
   ```

2. **Rotate Join Tokens Regularly**
   ```bash
   docker swarm join-token --rotate worker
   ```

3. **Use Secrets for Sensitive Data**
   ```bash
   echo "mypassword" | docker secret create db_password -
   
   docker service create \
     --name app \
     --secret db_password \
     myapp:latest
   ```

4. **Implement TLS for Services**

### Performance

1. **Resource Limits**
   ```bash
   docker service create \
     --name app \
     --limit-cpu 0.5 \
     --limit-memory 512M \
     --reserve-cpu 0.25 \
     --reserve-memory 256M \
     myapp:latest
   ```

2. **Health Checks**
   ```bash
   docker service create \
     --name app \
     --health-cmd "curl -f http://localhost/ || exit 1" \
     --health-interval 30s \
     --health-timeout 10s \
     --health-retries 3 \
     nginx:alpine
   ```

3. **Update Strategy**
   ```bash
   docker service create \
     --name app \
     --update-parallelism 2 \
     --update-delay 10s \
     --update-failure-action rollback \
     --update-max-failure-ratio 0.2 \
     myapp:latest
   ```

### Monitoring

1. **Service Stats**
   ```bash
   docker stats $(docker ps -q)
   ```

2. **Node Resources**
   ```bash
   docker node inspect manager --format '{{.Description.Resources}}'
   ```

3. **Service Placement**
   ```bash
   docker service ps --filter desired-state=running web-server
   ```

## Troubleshooting

### Common Issues

#### Swarm Initialization Fails

```bash
# Check firewall rules
# Ensure ports 2377, 7946, 4789 are open

# Check network connectivity
docker-machine ssh manager ping -c 3 192.168.99.101

# Re-initialize with different IP
docker swarm init --advertise-addr <correct-ip>
```

#### Cannot Join Worker

```bash
# Verify manager is reachable
docker-machine ssh worker1 ping -c 3 <manager-ip>

# Get fresh join token
docker-machine ssh manager "docker swarm join-token worker"

# Leave and rejoin
docker-machine ssh worker1 "docker swarm leave"
docker-machine ssh worker1 "docker swarm join ..."
```

#### Service Won't Start

```bash
# Check service logs
docker service logs my-service

# Inspect task that failed
docker service ps my-service --no-trunc

# Check node availability
docker node ls

# Check resource constraints
docker node inspect <node-id> --format '{{.Description.Resources}}'
```

#### Image Pull Errors

```bash
# Verify image exists
docker pull myapp:latest

# Check registry authentication
docker login

# Update service with different image
docker service update --image myapp:latest my-service
```

### Debugging Commands

```bash
# Get detailed error messages
docker service ps my-service --no-trunc --filter "desired-state=shutdown"

# Inspect failed task
docker inspect <task-id>

# Check manager logs
docker-machine ssh manager "sudo journalctl -u docker.service"

# Verify overlay network
docker network inspect my-overlay-network

# Test service connectivity
docker run --rm --network my-overlay-network \
  nicolaka/netshoot curl http://my-service:8080
```

## Conclusion

Congratulations! You've completed the Docker Orchestration guide and now possess advanced skills in container orchestration.

### Skills Mastered

✅ **Docker Machine Proficiency**
- Install and configure Docker Machine across platforms
- Provision Docker-enabled virtual machines
- Manage VM lifecycle and resources
- Configure networking and SSH access

✅ **Docker Swarm Expertise**
- Initialize and manage multi-node clusters
- Deploy and scale services across nodes
- Implement high availability architectures
- Configure load balancing and service discovery

✅ **Production-Ready Orchestration**
- Design fault-tolerant clusters
- Implement rolling updates with zero downtime
- Monitor and troubleshoot distributed systems
- Secure cluster communications

### Real-World Applications

You can now:
- Deploy microservices architectures across multiple hosts
- Build development environments that mirror production
- Implement continuous deployment pipelines
- Scale applications dynamically based on demand
- Achieve high availability and disaster recovery

### Next Steps

#### Expand Your Knowledge

1. **Advanced Orchestration**
   - Explore Kubernetes for enterprise-scale deployments
   - Learn service mesh technologies (Istio, Linkerd)
   - Study advanced networking (BGP, IPVLAN)

2. **Infrastructure as Code**
   - Terraform for infrastructure provisioning
   - Ansible for configuration management
   - GitOps workflows

3. **Observability**
   - Prometheus and Grafana for monitoring
   - ELK stack for log aggregation
   - Distributed tracing with Jaeger

4. **CI/CD Integration**
   - Jenkins with Docker
   - GitLab CI/CD pipelines
   - GitHub Actions for automation

#### Practice Projects

- Deploy a multi-tier web application (frontend, backend, database)
- Set up a CI/CD pipeline with automated deployments
- Implement blue-green or canary deployment strategies
- Build a highly available WordPress cluster
- Create a microservices-based e-commerce platform

### Additional Resources

#### Official Documentation
- [Docker Machine Docs](https://docs.docker.com/machine/)
- [Docker Swarm Docs](https://docs.docker.com/engine/swarm/)
- [Docker Services](https://docs.docker.com/engine/swarm/services/)
- [Swarm Networking](https://docs.docker.com/network/overlay/)

#### Community Resources
- [Docker Community Forums](https://forums.docker.com/)
- [Docker GitHub](https://github.com/docker)
- [Play with Docker](https://labs.play-with-docker.com/)
- [Docker Samples](https://github.com/dockersamples)

#### Books and Courses
- "Docker Deep Dive" by Nigel Poulton
- "The Docker Book" by James Turnbull
- Docker Certified Associate (DCA) certification
- Online platforms: A Cloud Guru, Pluralsight, Udemy

### Contributing

Found an issue or want to improve this guide? Contributions are welcome!

- Report issues on GitHub
- Submit pull requests with improvements
- Share your experience and use cases
- Help others in the community

### Final Thoughts

Container orchestration is a journey, not a destination. The technologies and best practices continue to evolve. Stay curious, keep experimenting, and engage with the community.

Remember:
- Start simple and iterate
- Monitor everything
- Automate repeatably
- Secure by default
- Document thoroughly

Happy orchestrating! 🚀

---

← [Back to Guide 1: Docker Installation](./01-docker-installation-guide.md) | [Main README](./README.md)
