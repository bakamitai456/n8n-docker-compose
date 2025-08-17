# N8N Docker Compose Setup

This repository contains a Docker Compose configuration for running n8n locally with PostgreSQL database.

## Prerequisites

- Docker
- Docker Compose

## Quick Start

1. **Clone or download this repository**

2. **Customize the configuration** (optional):
   - Edit `docker-compose.yml` to modify environment variables
   - Change default credentials (admin/password)
   - Update SMTP settings if you want email notifications

3. **Start the services**:
   ```bash
   docker-compose up -d
   ```

4. **Access n8n**:
   - Open your browser and go to: http://localhost:5678
   - Login with:
     - Username: `admin`
     - Password: `password`

## Configuration

### Environment Variables

The main configuration options in `docker-compose.yml`:

- **Authentication**: Basic auth is enabled by default
- **Database**: PostgreSQL is used for data persistence
- **Port**: n8n runs on port 5678
- **SMTP**: Configured for Gmail (update with your credentials)

### Important Security Notes

⚠️ **Before using in production**:

1. Change the default password (`N8N_BASIC_AUTH_PASSWORD`)
2. Update the encryption key (`N8N_ENCRYPTION_KEY`)
3. Configure proper SMTP settings
4. Consider using environment files for sensitive data

### Custom Configuration

You can mount custom configurations by creating a `n8n-custom` directory in the same folder as `docker-compose.yml`.

## Services

### N8N
- **Image**: n8nio/n8n:latest
- **Port**: 5678
- **Data**: Persisted in Docker volume `n8n_data`

### PostgreSQL
- **Image**: postgres:15-alpine
- **Port**: 5432 (exposed for debugging)
- **Database**: n8n
- **Credentials**: n8n/n8n_password
- **Data**: Persisted in Docker volume `postgres_data`

## Useful Commands

```bash
# Start services
docker-compose up -d

# View logs
docker-compose logs -f n8n

# Stop services
docker-compose down

# Stop and remove volumes (⚠️ This will delete all data)
docker-compose down -v

# Restart n8n only
docker-compose restart n8n

# Update to latest version
docker-compose pull
docker-compose up -d
```

## Troubleshooting

### Common Issues

1. **Port already in use**: Change the port mapping in `docker-compose.yml`
2. **Database connection issues**: Ensure PostgreSQL container is running
3. **Permission issues**: Check Docker volume permissions

### Logs

```bash
# View n8n logs
docker-compose logs n8n

# View PostgreSQL logs
docker-compose logs postgres

# View all logs
docker-compose logs
```

## Backup and Restore

### Backup
```bash
# Backup n8n data
docker run --rm -v n8n_n8n_data:/data -v $(pwd):/backup alpine tar czf /backup/n8n-backup.tar.gz -C /data .

# Backup PostgreSQL data
docker run --rm -v n8n_postgres_data:/data -v $(pwd):/backup alpine tar czf /backup/postgres-backup.tar.gz -C /data .
```

### Restore
```bash
# Restore n8n data
docker run --rm -v n8n_n8n_data:/data -v $(pwd):/backup alpine tar xzf /backup/n8n-backup.tar.gz -C /data

# Restore PostgreSQL data
docker run --rm -v n8n_postgres_data:/data -v $(pwd):/backup alpine tar xzf /backup/postgres-backup.tar.gz -C /data
```

## Environment File (Optional)

For better security, create a `.env` file:

```env
N8N_BASIC_AUTH_USER=admin
N8N_BASIC_AUTH_PASSWORD=your-secure-password
N8N_ENCRYPTION_KEY=your-secure-encryption-key
DB_POSTGRESDB_PASSWORD=your-secure-db-password
```

Then update `docker-compose.yml` to use these variables instead of hardcoded values.

## Support

- [N8N Documentation](https://docs.n8n.io/)
- [N8N Community](https://community.n8n.io/)
- [Docker Documentation](https://docs.docker.com/)
