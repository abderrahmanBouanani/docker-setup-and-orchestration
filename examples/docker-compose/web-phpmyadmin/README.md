# Web Stack with phpMyAdmin

A complete web stack with Nginx, MySQL, and phpMyAdmin for database management.

## Services

- **Nginx**: Web server
- **MySQL**: Database server
- **phpMyAdmin**: Web-based MySQL administration

## Quick Start

```bash
# Start all services
docker-compose up -d

# Check status
docker-compose ps

# View logs
docker-compose logs -f

# Stop services
docker-compose down
```

## Access

- **Nginx**: http://localhost
- **phpMyAdmin**: http://localhost:8080
  - Username: `root`
  - Password: `rootpass123`
- **MySQL**: localhost:3306
  - Root password: `rootpass123`
  - Database: `webapp`
  - User: `webuser`
  - Password: `webpass123`

## Customization

### Add Static Content

Create an `html` folder and add your files:

```bash
mkdir html
echo "<h1>Hello Docker!</h1>" > html/index.html
```

### Connect to MySQL

```bash
# Using docker-compose
docker-compose exec database mysql -u root -p

# Using MySQL client
mysql -h localhost -P 3306 -u webuser -p
```

## Production Notes

⚠️ **Security Warning**: This configuration uses simple passwords for demonstration purposes. In production:

- Use strong, randomly generated passwords
- Store credentials in environment files (`.env`)
- Use Docker secrets for sensitive data
- Enable SSL/TLS encryption
- Implement proper firewall rules
- Regular security updates

## Data Persistence

MySQL data is stored in the `db-data` volume. To remove data:

```bash
docker-compose down -v
```
