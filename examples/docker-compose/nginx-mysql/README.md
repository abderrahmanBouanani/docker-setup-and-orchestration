# Nginx + MySQL Example

This example demonstrates a simple web stack with Nginx and MySQL.

## Structure

- `docker-compose.yml` - Main compose configuration
- `nginx.conf` - Nginx configuration (optional)
- `html/` - Static web content (optional)

## Usage

```bash
# Start the stack
docker-compose up -d

# Check status
docker-compose ps

# View logs
docker-compose logs -f

# Connect to MySQL
docker-compose exec database mysql -u root -p

# Stop the stack
docker-compose down

# Stop and remove volumes
docker-compose down -v
```

## Accessing Services

- **Nginx**: http://localhost
- **MySQL**: localhost:3306
  - Root password: `secure_password`
  - Database: `myapp_db`
  - User: `appuser`
  - Password: `appuser_password`

## Notes

- MySQL data persists in a named volume `mysql-data`
- Both services are on a custom bridge network `app-network`
- Services automatically restart unless manually stopped
