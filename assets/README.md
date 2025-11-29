# Assets

This folder contains screenshots and visual assets used in the guides.

## Structure

- **installation/** - Screenshots for the [Docker Installation Guide](../01-docker-installation-guide.md)
- **orchestration/** - Screenshots for the [Docker Orchestration Guide](../02-docker-orchestration-guide.md)

## Screenshot Reference

### Installation Guide Screenshots

| File | Description |
|------|-------------|
| `1.png` | Docker service status verification |
| `2.png` | Hello-world container execution |
| `3.png` | Loading Docker image from TAR |
| `4.png` | Saving Docker image to TAR |
| `5.png` | Listing available Docker images |
| `6.png` | Starting Debian container interactively |
| `7.png` | Listing running and stopped containers |
| `8.png` | Installing Python in container |
| `9.png` | Viewing container logs |
| `10.png` | Hadoop image from Docker Hub |
| `11.png` | Starting Hadoop container |
| `12.png` | Verifying Hadoop processes with jps |
| `13.png` | Hadoop container IP address |
| `14.png` | Hadoop NameNode web interface |
| `15.png` | MapReduce job results |
| `16.png` | Docker Compose version |
| `17.png` | Docker Compose hello-world execution |
| `18.png` | Container verification after compose |
| `19.png` | MySQL connection and databases |
| `20.png` | phpMyAdmin web interface |

### Orchestration Guide Screenshots

| File | Description |
|------|-------------|
| `01_installation_docker_machine.png` | Docker Machine installation and version |
| `02_creation_machine_vm.png` | Creating Docker VM with VirtualBox |
| `03_configuration_environnement.png` | Environment variable configuration |
| `04_premier_conteneur_apache.png` | First Apache container on VM |
| `05_inspection_ssh.png` | SSH connection to Docker VM |
| `06_creation_noeuds_swarm.png` | Creating Swarm manager and worker nodes |
| `07_initialisation_swarm.png` | Swarm initialization on manager |
| `08_verification_swarm.png` | Verifying Swarm cluster nodes |
| `09_configuration_client_manager.png` | Configuring client for manager |
| `10_service_apache_replicas.png` | Apache service with replicas |
| `11_service_nginx_global.png` | Nginx service in global mode |
| `12_validation_nginx.png` | Nginx welcome page validation |

## Usage in Guides

These screenshots are referenced in the markdown guides using relative paths:

```markdown
![Description](./assets/installation/1.png)
```

## Adding New Screenshots

When adding new screenshots:

1. Use descriptive filenames
2. Optimize images for web (compress if needed)
3. Place in appropriate subfolder
4. Update this README with descriptions
5. Reference in the relevant guide

## Image Guidelines

- **Format**: PNG preferred for screenshots
- **Resolution**: Clear and readable text
- **Size**: Optimize for web (< 500KB when possible)
- **Content**: Show relevant information only
- **Privacy**: Remove sensitive data before committing

## Tools for Screenshots

- **Windows**: Snipping Tool, Win+Shift+S
- **macOS**: Cmd+Shift+4
- **Linux**: GNOME Screenshot, Flameshot, Spectacle

## Image Optimization

To optimize images before committing:

```bash
# Using ImageMagick
convert input.png -quality 85 output.png

# Using pngquant
pngquant --quality=65-80 input.png

# Using optipng
optipng -o7 input.png
```
