# Docker Swarm Examples

This directory contains examples and templates for deploying services on Docker Swarm clusters.

## Available Examples

### 1. Apache - Replicated Mode

**Location**: `apache-replicated/`

Demonstrates replicated service deployment:
- Multiple replicas distributed across nodes
- Load balancing across instances
- Service scaling
- Rolling updates

**Use Case**: Stateless web applications requiring horizontal scaling

[View Documentation](./apache-replicated/README.md)

---

### 2. Nginx - Global Mode

**Location**: `nginx-global/`

Demonstrates global service deployment:
- One container per node
- Automatic deployment on new nodes
- Infrastructure-level services
- Cluster-wide services

**Use Case**: Monitoring agents, log collectors, reverse proxies

[View Documentation](./nginx-global/README.md)

---

## Prerequisites

Before using these examples:

1. **Docker Swarm Cluster**
   - Initialized Swarm cluster
   - At least one manager node
   - One or more worker nodes

2. **Access Configuration**
   ```bash
   # Point Docker client to manager
   eval $(docker-machine env manager)
   
   # Verify cluster
   docker node ls
   ```

3. **Network Connectivity**
   - Nodes can communicate
   - Required ports open (2377, 7946, 4789)

## Quick Start

### Create a Swarm Cluster

```bash
# Create manager node
docker-machine create -d virtualbox manager

# Get manager IP
MANAGER_IP=$(docker-machine ip manager)

# Initialize Swarm
docker-machine ssh manager "docker swarm init --advertise-addr $MANAGER_IP"

# Create worker nodes
docker-machine create -d virtualbox worker1
docker-machine create -d virtualbox worker2

# Get join token
TOKEN=$(docker-machine ssh manager "docker swarm join-token worker -q")

# Join workers
docker-machine ssh worker1 "docker swarm join --token $TOKEN $MANAGER_IP:2377"
docker-machine ssh worker2 "docker swarm join --token $TOKEN $MANAGER_IP:2377"

# Configure client
eval $(docker-machine env manager)

# Verify cluster
docker node ls
```

## Service Deployment Modes

### Replicated Mode (Default)

Deploy specified number of replicas:

```bash
docker service create \
  --name my-app \
  --replicas 5 \
  --publish 8080:80 \
  nginx:alpine
```

**Characteristics:**
- Specify exact number of replicas
- Distributed across available nodes
- Load balanced automatically
- Can scale up/down

**Use Cases:**
- Web applications
- API services
- Stateless microservices
- Background workers

### Global Mode

Deploy one container per node:

```bash
docker service create \
  --name my-agent \
  --mode global \
  --publish 9090:9090 \
  monitoring-agent:latest
```

**Characteristics:**
- One task per node (always)
- Automatically deploys on new nodes
- Cannot specify replica count
- Scales with cluster size

**Use Cases:**
- Monitoring agents (Prometheus Node Exporter)
- Log collectors (Fluentd, Logstash)
- Security agents
- Reverse proxies (Traefik)

## Common Service Operations

### Create Service

```bash
# Basic service
docker service create --name web nginx:alpine

# With replicas
docker service create --name web --replicas 3 nginx:alpine

# With published port
docker service create --name web --publish 8080:80 nginx:alpine

# With environment variables
docker service create --name web --env KEY=value nginx:alpine

# With mount
docker service create --name web \
  --mount type=volume,source=data,target=/data \
  nginx:alpine
```

### Manage Services

```bash
# List services
docker service ls

# Inspect service
docker service inspect web

# View service logs
docker service logs web

# List service tasks
docker service ps web

# Scale service
docker service scale web=5

# Update service
docker service update --image nginx:latest web

# Remove service
docker service rm web
```

### Service Discovery

Services communicate by name:

```bash
# Backend service
docker service create --name backend \
  --network app-net \
  backend:latest

# Frontend service
docker service create --name frontend \
  --network app-net \
  --env BACKEND_URL=http://backend:8080 \
  frontend:latest
```

## Networking

### Create Overlay Network

```bash
# Create network
docker network create --driver overlay --attachable app-network

# Deploy service on network
docker service create \
  --name web \
  --network app-network \
  --replicas 3 \
  nginx:alpine
```

### Ingress Routing

Built-in load balancing:

```bash
# Any node can route to any service
curl http://<any-node-ip>:8080
```

## Service Constraints

### Node Role Constraints

```bash
# Deploy only on workers
docker service create \
  --name worker-app \
  --constraint 'node.role==worker' \
  --replicas 3 \
  myapp:latest

# Deploy only on managers
docker service create \
  --name admin-app \
  --constraint 'node.role==manager' \
  --replicas 1 \
  admin:latest
```

### Node Label Constraints

```bash
# Add labels to nodes
docker node update --label-add type=ssd worker1
docker node update --label-add zone=us-east worker2

# Deploy with label constraints
docker service create \
  --name database \
  --constraint 'node.labels.type==ssd' \
  --replicas 1 \
  postgres:14
```

### Placement Preferences

```bash
# Spread across availability zones
docker service create \
  --name web \
  --replicas 6 \
  --placement-pref 'spread=node.labels.zone' \
  nginx:alpine
```

## Service Updates

### Rolling Updates

```bash
# Update image with rolling update
docker service update \
  --image nginx:1.25-alpine \
  --update-parallelism 2 \
  --update-delay 10s \
  --update-failure-action rollback \
  web

# Monitor update
watch docker service ps web
```

### Update Configuration

```bash
# Change published port
docker service update --publish-rm 8080 web
docker service update --publish-add 9090:80 web

# Add environment variable
docker service update --env-add NEW_VAR=value web

# Change replicas
docker service update --replicas 10 web
```

### Rollback

```bash
# Rollback to previous version
docker service rollback web

# Automatic rollback on failure
docker service create \
  --name web \
  --update-failure-action rollback \
  --update-max-failure-ratio 0.2 \
  nginx:alpine
```

## Resource Management

### Set Limits

```bash
docker service create \
  --name web \
  --limit-cpu 0.5 \
  --limit-memory 512M \
  --reserve-cpu 0.25 \
  --reserve-memory 256M \
  nginx:alpine
```

### Health Checks

```bash
docker service create \
  --name web \
  --health-cmd "curl -f http://localhost/ || exit 1" \
  --health-interval 30s \
  --health-timeout 10s \
  --health-retries 3 \
  nginx:alpine
```

## Secrets Management

```bash
# Create secret
echo "my-secret-password" | docker secret create db_password -

# Use in service
docker service create \
  --name app \
  --secret db_password \
  myapp:latest

# Inside container, secret available at:
# /run/secrets/db_password
```

## Monitoring and Debugging

### Service Logs

```bash
# View logs
docker service logs web

# Follow logs
docker service logs -f web

# Logs with timestamps
docker service logs -t web

# Last 100 lines
docker service logs --tail 100 web
```

### Task Inspection

```bash
# List tasks
docker service ps web

# Show all tasks (including stopped)
docker service ps --no-trunc web

# Filter by state
docker service ps --filter "desired-state=running" web

# Show task errors
docker service ps --filter "desired-state=shutdown" web
```

### Node Information

```bash
# List nodes
docker node ls

# Inspect node
docker node inspect manager

# Node availability
docker node update --availability drain worker1
docker node update --availability active worker1
```

## Best Practices

### High Availability

1. **Use Multiple Managers**
   - 3 managers: Tolerate 1 failure
   - 5 managers: Tolerate 2 failures

2. **Distribute Workload**
   ```bash
   docker service create \
     --name web \
     --replicas 5 \
     --constraint 'node.role==worker' \
     nginx:alpine
   ```

3. **Enable Autolock**
   ```bash
   docker swarm update --autolock=true
   ```

### Performance

1. **Set Resource Limits**
   - Prevent resource exhaustion
   - Ensure fair resource distribution

2. **Use Health Checks**
   - Automatic recovery from failures
   - Better service reliability

3. **Optimize Updates**
   - Control update parallelism
   - Set appropriate delays
   - Configure rollback policies

### Security

1. **Use Secrets**
   - Never hardcode passwords
   - Rotate secrets regularly

2. **Network Isolation**
   - Separate frontend/backend networks
   - Use internal networks when possible

3. **Regular Updates**
   - Keep Docker Engine updated
   - Update images for security patches

## Troubleshooting

### Service Won't Start

```bash
# Check service logs
docker service logs my-service

# Inspect failed tasks
docker service ps my-service --no-trunc

# Check node resources
docker node inspect <node-id> --format '{{.Description.Resources}}'
```

### Network Issues

```bash
# Inspect network
docker network inspect <network-name>

# Test connectivity
docker run --rm --network <network-name> nicolaka/netshoot ping backend
```

### Port Conflicts

```bash
# Change published port
docker service update --publish-rm 8080 my-service
docker service update --publish-add 9090:80 my-service
```

## Additional Resources

- [Docker Swarm Documentation](https://docs.docker.com/engine/swarm/)
- [Service Documentation](https://docs.docker.com/engine/swarm/services/)
- [Swarm Networking](https://docs.docker.com/network/overlay/)
- [Secrets Management](https://docs.docker.com/engine/swarm/secrets/)
- [Main Orchestration Guide](../../02-docker-orchestration-guide.md)

## Contributing

To add a new example:

1. Create directory with descriptive name
2. Add comprehensive README.md
3. Include deployment commands
4. Document all options
5. Add monitoring and troubleshooting tips
6. Update this index
