# Apache Service - Replicated Mode

This example demonstrates deploying an Apache web server in replicated mode across a Docker Swarm cluster.

## Prerequisites

- Docker Swarm cluster initialized
- At least one manager node and two worker nodes

## Deployment

### Create the Service

```bash
# Deploy Apache with 3 replicas
docker service create \
  --name apache-web \
  --replicas 3 \
  --publish published=8080,target=80 \
  httpd:alpine
```

### Verify Deployment

```bash
# List services
docker service ls

# View service tasks
docker service ps apache-web

# Inspect service
docker service inspect --pretty apache-web
```

## Scaling

```bash
# Scale up to 5 replicas
docker service scale apache-web=5

# Scale down to 2 replicas
docker service scale apache-web=2

# Watch scaling in real-time
watch docker service ps apache-web
```

## Access

The service is accessible from any node in the Swarm:

```bash
# Get any node IP
NODE_IP=$(docker-machine ip manager)

# Test the service
curl http://$NODE_IP:8080
```

Or open in browser:
```
http://localhost:8080
```

## Load Balancing

Swarm automatically distributes requests across all replicas. Test it:

```bash
# Send multiple requests
for i in {1..10}; do
  curl http://localhost:8080
done
```

## Updates

```bash
# Update to Apache 2.4 with rolling update
docker service update \
  --image httpd:2.4-alpine \
  --update-parallelism 1 \
  --update-delay 10s \
  apache-web

# Monitor update progress
watch docker service ps apache-web
```

## Rollback

```bash
# Rollback to previous version
docker service rollback apache-web
```

## Service Logs

```bash
# View service logs
docker service logs apache-web

# Follow logs in real-time
docker service logs -f apache-web

# Last 100 lines
docker service logs --tail 100 apache-web
```

## Cleanup

```bash
# Remove the service
docker service rm apache-web
```

## Advanced Configuration

### With Resource Limits

```bash
docker service create \
  --name apache-web \
  --replicas 3 \
  --publish 8080:80 \
  --limit-cpu 0.5 \
  --limit-memory 256M \
  --reserve-cpu 0.25 \
  --reserve-memory 128M \
  httpd:alpine
```

### With Health Checks

```bash
docker service create \
  --name apache-web \
  --replicas 3 \
  --publish 8080:80 \
  --health-cmd "curl -f http://localhost/ || exit 1" \
  --health-interval 30s \
  --health-timeout 10s \
  --health-retries 3 \
  httpd:alpine
```

### With Constraints

```bash
# Deploy only to worker nodes
docker service create \
  --name apache-web \
  --replicas 3 \
  --publish 8080:80 \
  --constraint 'node.role==worker' \
  httpd:alpine
```

## Monitoring

```bash
# Real-time stats
docker stats $(docker ps -q)

# Service status
docker service ps apache-web --filter desired-state=running

# Node distribution
docker service ps apache-web --format "{{.Node}}: {{.CurrentState}}"
```
