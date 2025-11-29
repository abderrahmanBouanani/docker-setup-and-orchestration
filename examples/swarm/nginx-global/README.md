# Nginx Service - Global Mode

This example demonstrates deploying Nginx in global mode, ensuring one container runs on every node in the Swarm cluster.

## Prerequisites

- Docker Swarm cluster initialized
- Multiple nodes (manager and workers)

## Deployment

### Create Global Service

```bash
# Deploy Nginx in global mode
docker service create \
  --name nginx-global \
  --mode global \
  --publish published=8088,target=80 \
  nginx:alpine
```

### Verify Deployment

```bash
# List services
docker service ls

# View service tasks (one per node)
docker service ps nginx-global

# Inspect service
docker service inspect --pretty nginx-global
```

## Understanding Global Mode

In global mode:
- One container runs on **every** node in the cluster
- New nodes automatically get the service
- Perfect for monitoring agents, log collectors, or proxies
- Cannot specify replica count (automatically one per node)

## Access

Service is accessible on port 8088 from any node:

```bash
# Access from manager
curl http://$(docker-machine ip manager):8088

# Access from worker
curl http://$(docker-machine ip worker1):8088
```

## Use Cases

Global mode is ideal for:

1. **Monitoring Agents**
   ```bash
   docker service create \
     --name prometheus-node-exporter \
     --mode global \
     --publish 9100:9100 \
     prom/node-exporter
   ```

2. **Log Collectors**
   ```bash
   docker service create \
     --name fluentd \
     --mode global \
     --mount type=bind,source=/var/log,target=/fluentd/log \
     fluent/fluentd
   ```

3. **Reverse Proxies**
   ```bash
   docker service create \
     --name traefik \
     --mode global \
     --publish 80:80 \
     --publish 8080:8080 \
     traefik:v2.10
   ```

## Updates

```bash
# Update to latest Nginx
docker service update \
  --image nginx:latest \
  nginx-global

# Update with controlled rollout
docker service update \
  --image nginx:1.25-alpine \
  --update-parallelism 1 \
  --update-delay 10s \
  nginx-global
```

## Monitoring

```bash
# Check service logs
docker service logs -f nginx-global

# View task distribution
docker service ps nginx-global --format "table {{.Node}}\t{{.CurrentState}}\t{{.Error}}"

# Monitor resource usage
docker stats --no-stream
```

## Adding New Nodes

When you add a new node to the Swarm, Nginx will automatically deploy:

```bash
# Add a new worker
docker-machine create -d virtualbox worker3
docker-machine ssh worker3 "docker swarm join --token <TOKEN> <MANAGER-IP>:2377"

# Verify Nginx deployed on new node
docker service ps nginx-global
```

## Constraints

Even global services can have constraints:

```bash
# Deploy only on worker nodes
docker service create \
  --name nginx-workers-only \
  --mode global \
  --constraint 'node.role==worker' \
  --publish 8089:80 \
  nginx:alpine

# Deploy on nodes with specific label
docker node update --label-add type=edge worker1
docker service create \
  --name nginx-edge \
  --mode global \
  --constraint 'node.labels.type==edge' \
  --publish 8090:80 \
  nginx:alpine
```

## Service Logs

```bash
# All logs
docker service logs nginx-global

# From specific node
docker service logs nginx-global | grep "worker1"

# Last 50 lines
docker service logs --tail 50 nginx-global

# With timestamps
docker service logs -t nginx-global
```

## Cleanup

```bash
# Remove the service
docker service rm nginx-global
```

## Advanced Configuration

### With Volume Mounts

```bash
docker service create \
  --name nginx-global \
  --mode global \
  --publish 8088:80 \
  --mount type=bind,source=/host/config,target=/etc/nginx/conf.d \
  --mount type=volume,source=nginx-cache,target=/var/cache/nginx \
  nginx:alpine
```

### With Environment Variables

```bash
docker service create \
  --name nginx-global \
  --mode global \
  --publish 8088:80 \
  --env NGINX_ENVSUBST_OUTPUT_DIR=/etc/nginx \
  --env NGINX_HOST=example.com \
  nginx:alpine
```

### With Resource Limits

```bash
docker service create \
  --name nginx-global \
  --mode global \
  --publish 8088:80 \
  --limit-cpu 0.5 \
  --limit-memory 128M \
  --reserve-cpu 0.25 \
  --reserve-memory 64M \
  nginx:alpine
```

## Comparison: Global vs Replicated

| Feature | Global | Replicated |
|---------|--------|------------|
| Deployment | One per node | Specified count |
| Scaling | Automatic | Manual |
| Use Case | Infrastructure services | Application services |
| Node Addition | Auto-deploys | No change |
| Constraints | Supported | Supported |

## Troubleshooting

### Service Not Starting

```bash
# Check service logs
docker service logs nginx-global

# Inspect failed tasks
docker service ps nginx-global --no-trunc --filter "desired-state=shutdown"

# Check node availability
docker node ls
```

### Port Conflicts

```bash
# Check for port conflicts
docker service ps nginx-global

# Change published port
docker service update --publish-rm 8088 nginx-global
docker service update --publish-add 8089:80 nginx-global
```

## Best Practices

1. **Use Alpine images** for smaller footprint
2. **Set resource limits** to prevent one service from consuming all resources
3. **Implement health checks** for automatic recovery
4. **Use constraints** to control deployment
5. **Monitor logs** regularly
6. **Keep images updated** for security patches
