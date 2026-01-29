# Deployment Guide for Bun + Elysia.js

Complete deployment guide for Railway and VPS environments, with and without Docker.

---

## Table of Contents

1. [Railway Deployment](#1-railway-deployment)
   - [With Docker](#11-railway-with-docker)
   - [Without Docker (Native Bun)](#12-railway-without-docker)
2. [VPS Deployment](#2-vps-deployment)
   - [With Docker](#21-vps-with-docker)
   - [Without Docker (Manual)](#22-vps-without-docker)
3. [Nginx Configuration](#3-nginx-configuration)
4. [SSL/TLS with Let's Encrypt](#4-ssltls-with-lets-encrypt)
5. [Production Checklist](#5-production-checklist)

---

## 1. Railway Deployment

### 1.1 Railway with Docker

**Dockerfile** (production-optimized multi-stage build):

```dockerfile
# Dockerfile
FROM oven/bun:1.1 AS base
WORKDIR /app

# Install dependencies
FROM base AS deps
COPY package.json bun.lockb ./
RUN bun install --frozen-lockfile --production

# Build stage
FROM base AS builder
COPY package.json bun.lockb ./
RUN bun install --frozen-lockfile
COPY . .
# Add build step if needed
# RUN bun run build

# Production stage
FROM base AS runner
WORKDIR /app

ENV NODE_ENV=production

# Create non-root user
RUN addgroup --system --gid 1001 elysiajs && \
    adduser --system --uid 1001 elysia

COPY --from=deps /app/node_modules ./node_modules
COPY --from=builder /app .

USER elysia

EXPOSE 3000

CMD ["bun", "run", "src/index.ts"]
```

**.dockerignore**:

```dockerignore
node_modules
.git
.gitignore
README.md
.env
.env.*
!.env.example
Dockerfile
docker-compose*.yml
.dockerignore
*.log
.DS_Store
coverage
dist
```

**railway.toml**:

```toml
[build]
builder = "dockerfile"
dockerfilePath = "./Dockerfile"

[deploy]
startCommand = "bun run src/index.ts"
healthcheckPath = "/health"
healthcheckTimeout = 300
restartPolicyType = "on_failure"
restartPolicyMaxRetries = 3
```

---

### 1.2 Railway Without Docker

Railway natively detects and supports Bun projects.

**package.json**:

```json
{
  "name": "elysia-app",
  "version": "1.0.0",
  "scripts": {
    "start": "bun run src/index.ts",
    "dev": "bun run --watch src/index.ts"
  },
  "dependencies": {
    "elysia": "^1.1.0"
  }
}
```

**railway.toml** (for native Bun):

```toml
[build]
builder = "nixpacks"

[deploy]
startCommand = "bun run start"
healthcheckPath = "/health"
healthcheckTimeout = 300
```

**nixpacks.toml** (explicit Bun version):

```toml
[phases.setup]
nixPkgs = ["bun"]

[phases.install]
cmds = ["bun install --frozen-lockfile"]

[start]
cmd = "bun run src/index.ts"
```

**Railway CLI Commands**:

```bash
# Install Railway CLI
npm install -g @railway/cli

# Login and deploy
railway login
railway init
railway link

# Set environment variables
railway variables set DATABASE_URL="postgresql://..."
railway variables set JWT_SECRET="your-secret"
railway variables set NODE_ENV="production"

# Add services
railway add --database postgres
railway add --database redis

# Deploy
railway up

# View logs
railway logs
```

---

## 2. VPS Deployment

### 2.1 VPS with Docker

**docker-compose.yml**:

```yaml
version: '3.8'

services:
  app:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: elysia-app
    restart: unless-stopped
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
      - PORT=3000
      - DATABASE_URL=postgresql://postgres:${POSTGRES_PASSWORD}@db:5432/elysia_db
      - REDIS_URL=redis://redis:6379
      - JWT_SECRET=${JWT_SECRET}
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_started
    networks:
      - elysia-network
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3000/health"]
      interval: 30s
      timeout: 10s
      retries: 3

  db:
    image: postgres:16-alpine
    container_name: elysia-db
    restart: unless-stopped
    environment:
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=${POSTGRES_PASSWORD}
      - POSTGRES_DB=elysia_db
    volumes:
      - postgres_data:/var/lib/postgresql/data
    networks:
      - elysia-network
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    container_name: elysia-redis
    restart: unless-stopped
    command: redis-server --appendonly yes
    volumes:
      - redis_data:/data
    networks:
      - elysia-network

  nginx:
    image: nginx:alpine
    container_name: elysia-nginx
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
      - ./certbot/conf:/etc/letsencrypt:ro
      - ./certbot/www:/var/www/certbot:ro
    depends_on:
      - app
    networks:
      - elysia-network

volumes:
  postgres_data:
  redis_data:

networks:
  elysia-network:
    driver: bridge
```

**.env.example**:

```bash
NODE_ENV=production
PORT=3000

# Database
POSTGRES_PASSWORD=your-secure-password
DATABASE_URL=postgresql://postgres:your-secure-password@db:5432/elysia_db

# Redis
REDIS_URL=redis://redis:6379

# Security
JWT_SECRET=your-super-secret-key-minimum-32-chars

# Application
CORS_ORIGIN=https://yourdomain.com
```

**Docker Commands**:

```bash
# Start all services
docker compose up -d --build

# View logs
docker compose logs -f app

# Scale application
docker compose up -d --scale app=3

# Stop services
docker compose down

# Clean up
docker system prune -af
```

---

### 2.2 VPS Without Docker

**VPS Setup Script** (setup-vps.sh):

```bash
#!/bin/bash
set -e

echo "=== VPS Setup for Bun + Elysia ==="

# Update system
sudo apt update && sudo apt upgrade -y

# Install essentials
sudo apt install -y curl unzip git nginx certbot python3-certbot-nginx ufw

# Install Bun
curl -fsSL https://bun.sh/install | bash
export BUN_INSTALL="$HOME/.bun"
export PATH="$BUN_INSTALL/bin:$PATH"

# Configure firewall
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow ssh
sudo ufw allow 'Nginx Full'
sudo ufw --force enable

# Create app directory
sudo mkdir -p /var/www/elysia-app
sudo chown -R $USER:$USER /var/www/elysia-app

echo "=== Setup Complete ==="
```

**systemd Service** (/etc/systemd/system/elysia.service):

```ini
[Unit]
Description=Elysia.js Application
After=network.target

[Service]
Type=simple
User=www-data
Group=www-data
WorkingDirectory=/var/www/elysia-app

Environment=NODE_ENV=production
EnvironmentFile=/var/www/elysia-app/.env
Environment=PATH=/home/ubuntu/.bun/bin:/usr/bin:/bin

ExecStart=/home/ubuntu/.bun/bin/bun run src/index.ts

Restart=always
RestartSec=10

# Security
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=strict
ReadWritePaths=/var/www/elysia-app

[Install]
WantedBy=multi-user.target
```

**Service Management**:

```bash
# Reload systemd
sudo systemctl daemon-reload

# Enable and start service
sudo systemctl enable elysia
sudo systemctl start elysia

# Check status
sudo systemctl status elysia

# View logs
sudo journalctl -u elysia -f

# Restart
sudo systemctl restart elysia
```

**Deployment Script** (deploy.sh):

```bash
#!/bin/bash
set -e

APP_DIR="/var/www/elysia-app"

cd $APP_DIR

# Pull latest code
git fetch origin
git reset --hard origin/main

# Install dependencies
bun install --frozen-lockfile

# Run migrations
# bun run db:migrate

# Restart service
sudo systemctl restart elysia

# Health check
sleep 5
HTTP_STATUS=$(curl -s -o /dev/null -w "%{http_code}" http://localhost:3000/health)

if [ "$HTTP_STATUS" -eq 200 ]; then
    echo "Deployment successful!"
else
    echo "Health check failed!"
    exit 1
fi
```

---

## 3. Nginx Configuration

**Site Configuration** (/etc/nginx/sites-available/elysia):

```nginx
upstream elysia_backend {
    least_conn;
    server 127.0.0.1:3000;
    keepalive 32;
}

# HTTP - redirect to HTTPS
server {
    listen 80;
    server_name yourdomain.com www.yourdomain.com;

    location /.well-known/acme-challenge/ {
        root /var/www/certbot;
    }

    location / {
        return 301 https://$server_name$request_uri;
    }
}

# HTTPS
server {
    listen 443 ssl http2;
    server_name yourdomain.com www.yourdomain.com;

    # SSL certificates
    ssl_certificate /etc/letsencrypt/live/yourdomain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/yourdomain.com/privkey.pem;

    # SSL settings
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_prefer_server_ciphers off;
    ssl_session_cache shared:SSL:10m;

    # Security headers
    add_header Strict-Transport-Security "max-age=63072000" always;
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;

    # Gzip
    gzip on;
    gzip_types text/plain application/json application/javascript;

    # Rate limiting
    limit_req_zone $binary_remote_addr zone=api:10m rate=10r/s;

    # API routes
    location /api {
        limit_req zone=api burst=20 nodelay;

        proxy_pass http://elysia_backend;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # WebSocket
    location /ws {
        proxy_pass http://elysia_backend;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_read_timeout 86400s;
    }

    # Health check (no rate limit)
    location /health {
        proxy_pass http://elysia_backend;
        proxy_set_header Host $host;
    }

    # Default
    location / {
        proxy_pass http://elysia_backend;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

**Enable Configuration**:

```bash
# Enable site
sudo ln -sf /etc/nginx/sites-available/elysia /etc/nginx/sites-enabled/

# Remove default
sudo rm -f /etc/nginx/sites-enabled/default

# Test and reload
sudo nginx -t && sudo systemctl reload nginx
```

---

## 4. SSL/TLS with Let's Encrypt

**Initial Setup**:

```bash
#!/bin/bash
DOMAIN="yourdomain.com"
EMAIL="admin@yourdomain.com"

# Obtain certificate
sudo certbot --nginx \
    -d $DOMAIN \
    -d www.$DOMAIN \
    --email $EMAIL \
    --agree-tos \
    --non-interactive \
    --redirect

# Test auto-renewal
sudo certbot renew --dry-run
```

**Manual Renewal**:

```bash
sudo certbot renew
sudo systemctl reload nginx
```

---

## 5. Production Checklist

### Environment Configuration

```typescript
// src/config/env.ts
import { z } from 'zod';

const envSchema = z.object({
  NODE_ENV: z.enum(['development', 'production', 'test']).default('development'),
  PORT: z.coerce.number().default(3000),
  DATABASE_URL: z.string().url(),
  REDIS_URL: z.string().url().optional(),
  JWT_SECRET: z.string().min(32),
  CORS_ORIGIN: z.string().default('*'),
});

export const env = envSchema.parse(process.env);
```

### Production Elysia App

```typescript
// src/index.ts
import { Elysia } from 'elysia';
import { cors } from '@elysiajs/cors';
import { swagger } from '@elysiajs/swagger';
import { env } from './config/env';

const app = new Elysia()
  .use(cors({
    origin: env.NODE_ENV === 'production'
      ? env.CORS_ORIGIN.split(',')
      : true,
  }))
  .use(env.NODE_ENV !== 'production' ? swagger() : (app) => app)

  // Health endpoints
  .get('/health', async () => ({
    status: 'healthy',
    timestamp: new Date().toISOString(),
    uptime: process.uptime(),
  }))
  .get('/ready', () => ({ ready: true }))
  .get('/live', () => ({ alive: true }))

  // API routes
  .group('/api/v1', (app) =>
    app.get('/', () => ({ message: 'API v1' }))
  )

  // Error handling
  .onError(({ code, error, set }) => {
    console.error({ code, error: error.message });

    if (code === 'NOT_FOUND') {
      set.status = 404;
      return { error: 'Not Found' };
    }

    set.status = 500;
    return {
      error: env.NODE_ENV === 'production'
        ? 'Internal Server Error'
        : error.message,
    };
  })

  .listen(env.PORT);

// Graceful shutdown
const shutdown = async (signal: string) => {
  console.log(`${signal} received, shutting down...`);
  await app.stop();
  process.exit(0);
};

process.on('SIGTERM', () => shutdown('SIGTERM'));
process.on('SIGINT', () => shutdown('SIGINT'));

console.log(`Server running on port ${app.server?.port}`);
```

### Deployment Checklist

- [ ] Environment variables configured
- [ ] Database connection pooling enabled
- [ ] Health check endpoint implemented
- [ ] CORS configured for production domains
- [ ] Rate limiting enabled
- [ ] SSL/TLS certificates installed
- [ ] Nginx reverse proxy configured
- [ ] Systemd service or Docker container running
- [ ] Log aggregation configured
- [ ] Monitoring/alerting set up
- [ ] Backup strategy implemented
- [ ] CI/CD pipeline configured

---

## Quick Reference

| Platform | Method | Best For |
|----------|--------|----------|
| Railway + Docker | Container-based | Full control, custom setup |
| Railway Native | Nixpacks auto-detect | Quick deployment, simplicity |
| VPS + Docker | docker-compose | Production, scaling |
| VPS Manual | systemd + nginx | Maximum performance |

### Useful Commands

```bash
# Railway
railway up                    # Deploy
railway logs                  # View logs
railway variables set KEY=val # Set env var

# Docker
docker compose up -d --build  # Start
docker compose logs -f        # Logs
docker compose down           # Stop

# systemd
sudo systemctl restart elysia # Restart
sudo journalctl -u elysia -f  # Logs

# Nginx
sudo nginx -t                 # Test config
sudo systemctl reload nginx   # Reload

# SSL
sudo certbot renew            # Renew certs
```
