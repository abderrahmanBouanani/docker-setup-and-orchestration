# Docker Setup and Orchestration Guides

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Docker Compose](https://img.shields.io/badge/Docker_Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Docker Swarm](https://img.shields.io/badge/Docker_Swarm-2496ED?style=for-the-badge&logo=docker&logoColor=white)

A comprehensive collection of professional guides for Docker containerization, from installation to advanced orchestration with Docker Machine and Docker Swarm.

## 📚 Table of Contents

- [Overview](#overview)
- [Guides](#guides)
- [Prerequisites](#prerequisites)
- [What You'll Learn](#what-youll-learn)
- [Getting Started](#getting-started)
- [Repository Structure](#repository-structure)
- [Contributing](#contributing)
- [License](#license)

## 🎯 Overview

This repository contains two comprehensive guides designed to help you master Docker containerization and orchestration:

1. **Docker Installation and Configuration** - A complete guide covering Docker setup, image management, container operations, and Docker Compose basics
2. **Docker Orchestration with Machine and Swarm** - Advanced orchestration techniques using Docker Machine for VM provisioning and Docker Swarm for cluster management

Whether you're just getting started with containers or looking to implement production-grade orchestration, these guides provide practical, hands-on experience with real-world scenarios.

## 📖 Guides

### [Guide 1: Docker Installation and Configuration](./01-docker-installation-guide.md)

**Topics Covered:**
- Docker CE installation on Ubuntu/Linux
- Docker image management (pull, save, load, list)
- Container lifecycle operations
- Package installation in containers
- Container monitoring and logging
- Deploying Hadoop in Docker
- Docker Compose fundamentals
- Multi-container applications (Nginx, MySQL, phpMyAdmin)

**Best For:** Beginners to intermediate users who want to understand Docker fundamentals and basic multi-container orchestration.

### [Guide 2: Docker Orchestration - Machine and Swarm](./02-docker-orchestration-guide.md)

**Topics Covered:**
- Docker Machine installation and configuration
- Creating and managing Docker VMs
- Docker Swarm cluster architecture
- Initializing multi-node Swarm clusters
- Manager and worker node management
- Service deployment strategies (replicated & global modes)
- Load balancing and high availability
- Service scaling and updates

**Best For:** Intermediate to advanced users ready to deploy containerized applications in clustered environments.

## ✅ Prerequisites

Before starting with these guides, ensure you have:

- **Operating System**: 
  - Ubuntu 18.04+ or other Linux distribution (for Guide 1)
  - Windows 10/11 with PowerShell or macOS (for Guide 2)
- **Hardware Requirements**:
  - Minimum 4GB RAM (8GB+ recommended for orchestration)
  - 20GB+ free disk space
  - Virtualization enabled in BIOS (for Docker Machine/VirtualBox)
- **Software**:
  - VirtualBox (for Docker Machine in Guide 2)
  - Terminal/Command-line access
  - Basic understanding of Linux commands
- **Knowledge**:
  - Basic command-line proficiency
  - Understanding of networking concepts (ports, IPs)
  - Familiarity with YAML syntax (helpful but not required)

## 🎓 What You'll Learn

By completing both guides, you will gain:

### Core Skills
- ✅ Install and configure Docker on various platforms
- ✅ Manage Docker images and containers efficiently
- ✅ Build and deploy multi-container applications
- ✅ Use Docker Compose for local development environments
- ✅ Provision Docker hosts with Docker Machine
- ✅ Create and manage Docker Swarm clusters
- ✅ Deploy and scale services across multiple nodes
- ✅ Implement high availability and fault tolerance

### Practical Applications
- Deploy web applications with databases
- Set up development environments that mirror production
- Manage containerized big data platforms (Hadoop)
- Orchestrate microservices architectures
- Implement CI/CD-friendly container workflows

### Production Readiness
- Container monitoring and debugging techniques
- Service discovery and load balancing
- Rolling updates and zero-downtime deployments
- Resource management and optimization
- Security best practices

## 🚀 Getting Started

1. **Clone this repository**:
   ```bash
   git clone https://github.com/yourusername/docker-setup-and-orchestration.git
   cd docker-setup-and-orchestration
   ```

2. **Start with Guide 1** if you're new to Docker:
   - Follow [Docker Installation and Configuration Guide](./01-docker-installation-guide.md)
   - Complete all sections sequentially
   - Try the hands-on examples provided

3. **Progress to Guide 2** for orchestration:
   - Follow [Docker Orchestration Guide](./02-docker-orchestration-guide.md)
   - Set up your Swarm cluster
   - Deploy sample services

4. **Experiment and Practice**:
   - Modify the examples to fit your use cases
   - Try deploying your own applications
   - Explore additional Docker features

## 📁 Repository Structure

```
docker-setup-and-orchestration/
├── README.md                           # This file
├── 01-docker-installation-guide.md     # Beginner to intermediate guide
├── 02-docker-orchestration-guide.md    # Advanced orchestration guide
├── assets/                             # Images and diagrams
│   ├── installation/                   # Screenshots for Guide 1
│   └── orchestration/                  # Screenshots for Guide 2
└── examples/                           # Sample configurations
    ├── docker-compose/                 # Docker Compose examples
    │   ├── nginx-mysql/
    │   ├── hadoop-cluster/
    │   └── web-phpmyadmin/
    └── swarm/                          # Swarm service definitions
        ├── apache-replicated/
        └── nginx-global/
```

## 🤝 Contributing

Contributions are welcome! If you'd like to improve these guides:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/improvement`)
3. Make your changes and commit (`git commit -am 'Add improvement'`)
4. Push to the branch (`git push origin feature/improvement`)
5. Create a Pull Request

**Areas for Contribution:**
- Additional examples and use cases
- Corrections or clarifications
- Updated screenshots or diagrams
- New sections on related topics
- Translations to other languages

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🌟 Acknowledgments

- **Author**: Abderrahman BOUANANI
- Docker documentation and community
- Open-source projects: Nginx, MySQL, phpMyAdmin, Hadoop
- Container orchestration ecosystem contributors

## 📞 Support

If you encounter issues or have questions:

- **Issues**: Open an issue in this repository
- **Discussions**: Use GitHub Discussions for questions and ideas
- **Documentation**: Refer to [official Docker docs](https://docs.docker.com/)

## 🔗 Useful Resources

- [Docker Documentation](https://docs.docker.com/)
- [Docker Hub](https://hub.docker.com/)
- [Docker Compose Documentation](https://docs.docker.com/compose/)
- [Docker Swarm Documentation](https://docs.docker.com/engine/swarm/)
- [Docker Machine Documentation](https://docs.docker.com/machine/)

---

**Ready to containerize?** Start with [Guide 1: Docker Installation and Configuration](./01-docker-installation-guide.md) →
