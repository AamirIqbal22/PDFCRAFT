# DEPLOYMENT GUIDE

Complete instructions for deploying PDFCraft to production on various platforms.

---

## Table of Contents
1. [Docker Local Deployment](#docker-local-deployment)
2. [AWS Deployment](#aws-deployment)
3. [DigitalOcean Deployment](#digitalocean-deployment)
4. [Railway Deployment](#railway-deployment)
5. [Security Checklist](#security-checklist)

---

## Docker Local Deployment

### Prerequisites
- Docker Desktop installed
- Docker Compose installed
- Git installed

### Steps

```bash
# Clone repository
git clone https://github.com/yourusername/pdf-platform.git
cd pdf-platform

# Create environment file
cp .env.example .env.local

# Update environment variables
nano .env.local

# Build and run
docker-compose -f docker-compose.yml up -d

# Initialize database
docker-compose exec backend npm run migrate

# Access application
# Frontend: http://localhost:3000
# Backend: http://localhost:5000
# API Docs: http://localhost:5000/api/docs
```

### Verify Services

```bash
# Check all services
docker-compose ps

# View logs
docker-compose logs -f backend
docker-compose logs -f python-worker
docker-compose logs -f nginx

# Stop services
docker-compose down

# Clean up volumes
docker-compose down -v
```

---

## AWS Deployment

### Architecture
- **EC2**: Node.js backend + React frontend
- **RDS**: PostgreSQL database
- **S3**: File storage
- **CloudFront**: CDN
- **Lambda**: Optional for workers

### Step 1: Create EC2 Instance

```bash
# Launch EC2 instance
# - AMI: Ubuntu 22.04 LTS
# - Type: t3.medium (minimum)
# - Storage: 50GB SSD
# - Security Group: Allow ports 80, 443, 22

# Connect to instance
ssh -i your-key.pem ubuntu@your-ec2-ip

# Update system
sudo apt update && sudo apt upgrade -y

# Install Docker
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh

# Add user to docker group
sudo usermod -aG docker $USER

# Install Docker Compose
sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
```

### Step 2: Create RDS Database

```bash
# In AWS Console:
1. Go to RDS > Create database
2. Select PostgreSQL
3. Choose db.t3.micro (free tier eligible)
4. Create master username: postgres
5. Generate strong password
6. Public accessibility: No (unless needed)
7. Create security group for RDS
8. Create database

# Get endpoint from RDS dashboard
# Update .env: DB_HOST=your-rds-endpoint.amazonaws.com
```

### Step 3: Create S3 Bucket

```bash
# In AWS Console or via AWS CLI:
aws s3 mb s3://pdfcraft-files-YOUR-ACCOUNT-ID

# Create IAM user with S3 access
# Generate access keys
# Update .env with AWS credentials
```

### Step 4: Deploy Application

```bash
# SSH into EC2
ssh -i your-key.pem ubuntu@your-ec2-ip

# Clone repository
git clone https://github.com/yourusername/pdf-platform.git
cd pdf-platform

# Create .env file
cat > .env << EOF
NODE_ENV=production
DB_HOST=your-rds-endpoint.amazonaws.com
DB_USER=postgres
DB_PASSWORD=your-strong-password
JWT_SECRET=$(openssl rand -base64 32)
STRIPE_SECRET_KEY=your_stripe_key
AWS_ACCESS_KEY_ID=your_key
AWS_SECRET_ACCESS_KEY=your_secret
FRONTEND_URL=https://yourdomain.com
EOF

# Start services
docker-compose up -d

# Check status
docker-compose ps
docker-compose logs -f backend
```

### Step 5: Setup SSL Certificate (Let's Encrypt)

```bash
# Install Certbot
sudo apt install certbot python3-certbot-nginx -y

# Get certificate
sudo certbot certonly --standalone -d yourdomain.com -d www.yourdomain.com

# Update Nginx config with SSL paths
# Copy certificates to ./ssl directory
sudo cp /etc/letsencrypt/live/yourdomain.com/fullchain.pem ./ssl/cert.pem
sudo cp /etc/letsencrypt/live/yourdomain.com/privkey.pem ./ssl/key.pem
sudo chown $USER:$USER ./ssl/*

# Restart Nginx
docker-compose restart nginx

# Setup auto-renewal
sudo systemctl enable certbot.timer
sudo systemctl start certbot.timer
```

### Step 6: Setup CloudFront (Optional)

```bash
# In AWS Console:
1. Go to CloudFront > Create distribution
2. Origin: your EC2 public IP
3. Viewer protocol policy: Redirect HTTP to HTTPS
4. Compress objects automatically: Yes
5. Create distribution
6. Update DNS CNAME to CloudFront domain
```

### Monitoring & Maintenance

```bash
# Monitor memory and CPU
docker stats

# Backup database
docker-compose exec postgres pg_dump -U postgres pdf_platform > backup.sql

# View error logs
tail -f /var/log/nginx/error.log

# Check disk space
df -h
```

---

## DigitalOcean Deployment

### Using DigitalOcean App Platform (Recommended)

```yaml
# app.yaml
name: pdf-platform
services:
- name: backend
  github:
    repo: yourusername/pdf-platform
    branch: main
  dockerfile_path: Dockerfile
  http_port: 5000
  envs:
  - key: NODE_ENV
    value: production
  - key: DB_HOST
    scope: RUN_AND_BUILD_TIME
    value: ${db.hostname}
  - key: DB_USER
    scope: RUN_AND_BUILD_TIME
    value: ${db.username}
  - key: DB_PASSWORD
    scope: RUN_AND_BUILD_TIME
    value: ${db.password}

- name: frontend
  github:
    repo: yourusername/pdf-platform
    branch: main
  source_dir: frontend
  build_command: npm run build
  http_port: 3000

- name: python-worker
  github:
    repo: yourusername/pdf-platform
    branch: main
  dockerfile_path: Dockerfile.worker
  http_port: 5001

databases:
- name: db
  engine: PG
  version: "15"
```

### Step-by-Step

```bash
# 1. Create DigitalOcean account and generate token

# 2. Install doctl
cd ~
wget https://github.com/digitalocean/doctl/releases/download/v1.98.4/doctl-1.98.4-linux-amd64.tar.gz
tar xf ~/doctl-1.98.4-linux-amd64.tar.gz
sudo mv ~/doctl /usr/local/bin

# 3. Connect to DigitalOcean
doctl auth init

# 4. Create App
doctl apps create --spec app.yaml

# 5. Or use DigitalOcean App Platform Console
# - Go to https://cloud.digitalocean.com/apps
# - Click Create App
# - Connect GitHub repo
# - Upload app.yaml
# - Deploy
```

---

## Railway Deployment

### Easiest Option

```bash
# Install Railway CLI
npm i -g @railway/cli

# Login
railway login

# Initialize project
railway init

# Create environment
railway environment create

# Create services
railway service new postgres
railway service new redis

# Deploy backend
railway up

# Deploy frontend
cd frontend
railway up

# View logs
railway logs

# Open dashboard
railway open
```

### railway.json

```json
{
  "name": "pdf-platform",
  "services": [
    {
      "name": "backend",
      "image": "node:18",
      "buildCommand": "npm install && npm run migrate",
      "startCommand": "npm start"
    },
    {
      "name": "frontend",
      "image": "node:18",
      "buildCommand": "cd frontend && npm install && npm run build",
      "startCommand": "serve -s frontend/build -l 3000"
    },
    {
      "name": "python-worker",
      "image": "python:3.11",
      "buildCommand": "pip install -r pdf_worker/requirements.txt",
      "startCommand": "python pdf_worker/app.py"
    }
  ],
  "variables": {
    "NODE_ENV": "production",
    "JWT_SECRET": "${{ secrets.JWT_SECRET }}",
    "STRIPE_SECRET_KEY": "${{ secrets.STRIPE_SECRET_KEY }}"
  }
}
```

---

## Security Checklist

### Before Production

- [ ] Change all default passwords
- [ ] Set strong JWT_SECRET (32+ characters)
- [ ] Enable HTTPS/SSL
- [ ] Configure firewall rules
- [ ] Set up database backups
- [ ] Enable database encryption
- [ ] Configure rate limiting
- [ ] Add security headers
- [ ] Setup CORS properly
- [ ] Implement API authentication
- [ ] Use environment variables
- [ ] Enable logging/monitoring
- [ ] Setup error tracking (Sentry)
- [ ] Configure CDN
- [ ] Setup DDoS protection
- [ ] Enable 2FA for admin
- [ ] Regular security updates

### Environment Variables

```bash
# NEVER commit these to git
# Store in secure secret manager:
# - AWS Secrets Manager
# - DigitalOcean App Platform Secrets
# - Railway Secrets
# - Vercel Environment Variables

# Change ALL default values:
- JWT_SECRET
- JWT_REFRESH_SECRET
- DB_PASSWORD
- STRIPE_SECRET_KEY
- AWS_ACCESS_KEY_ID
- AWS_SECRET_ACCESS_KEY
```

### Monitoring

```bash
# Setup monitoring with:
- DataDog
- New Relic
- CloudWatch (AWS)
- Sentry (error tracking)

# Setup alerts for:
- High error rates
- High latency
- Database connection issues
- Disk space warnings
- Memory usage spikes
```

### Backups

```bash
# Daily database backups
0 2 * * * docker-compose exec postgres pg_dump -U postgres pdf_platform > /backups/db_$(date +\%Y\%m\%d).sql

# Store backups in S3
aws s3 sync /backups s3://pdfcraft-backups/

# Test restore regularly
```

---

## Post-Deployment

1. **Monitor Logs**
   ```bash
   # Check daily for errors
   docker-compose logs --tail 100 backend
   ```

2. **Database Maintenance**
   ```bash
   # Analyze query performance
   # Vacuum & reindex tables monthly
   ```

3. **Security Updates**
   ```bash
   # Check for dependency vulnerabilities
   npm audit
   pip check
   ```

4. **Performance Tuning**
   - Monitor API response times
   - Check database query performance
   - Optimize images and PDFs
   - Enable caching

5. **Scaling (if needed)**
   - Use load balancer
   - Scale backend horizontally
   - Use Redis for caching
   - Use CDN for static assets

---

## Troubleshooting

### Port Already in Use
```bash
# Find and kill process
lsof -i :5000
kill -9 PID
```

### Database Connection Failed
```bash
# Check connection string
# Verify firewall rules
# Check database status
docker-compose logs postgres
```

### Out of Disk Space
```bash
# Clean up old data
docker system prune -a
docker volume prune
```

### High Memory Usage
```bash
# Check memory
docker stats

# Restart service
docker-compose restart backend
```

For more help, see CONTRIBUTING.md
