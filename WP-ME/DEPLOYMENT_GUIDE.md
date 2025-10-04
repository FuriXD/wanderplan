# Deployment Guide - Travel Planning System

## 🚀 Hosting Options Overview

This guide covers deploying the complete travel planning system with database, API, frontend, and third-party integrations.

---

## Option 1: AWS (Recommended for Production)

### Architecture
```
CloudFront (CDN) → S3 (Static Files)
                 ↓
Route 53 (DNS) → ALB → ECS/EC2 (API)
                       ↓
                   RDS PostgreSQL
                   ElastiCache Redis
                   S3 (File Storage)
```

### Cost Estimate
- **Small Scale** (1k users): ~$150/month
- **Medium Scale** (10k users): ~$500/month
- **Large Scale** (100k+ users): ~$2,500/month

### Step-by-Step AWS Deployment

#### 1. Prerequisites
```bash
# Install AWS CLI
curl "https://awscli.amazonaws.com/AWSCLIV2.pkg" -o "AWSCLIV2.pkg"
sudo installer -pkg AWSCLIV2.pkg -target /

# Configure AWS credentials
aws configure
# Enter: Access Key ID, Secret Access Key, Region (us-east-1), Output (json)
```

#### 2. Create S3 Buckets
```bash
# For static frontend files
aws s3 mb s3://travelplanner-frontend --region us-east-1

# For itinerary storage
aws s3 mb s3://travelplanner-itineraries --region us-east-1

# For backups
aws s3 mb s3://travelplanner-backups --region us-east-1

# Enable versioning for itineraries
aws s3api put-bucket-versioning \
  --bucket travelplanner-itineraries \
  --versioning-configuration Status=Enabled

# Enable encryption
aws s3api put-bucket-encryption \
  --bucket travelplanner-itineraries \
  --server-side-encryption-configuration '{
    "Rules": [{
      "ApplyServerSideEncryptionByDefault": {
        "SSEAlgorithm": "AES256"
      }
    }]
  }'
```

#### 3. Deploy Frontend to S3
```bash
# Upload static files
aws s3 sync . s3://travelplanner-frontend \
  --exclude "*" \
  --include "*.html" \
  --include "*.css" \
  --include "*.js" \
  --include "*.json" \
  --cache-control "max-age=3600"

# Enable static website hosting
aws s3 website s3://travelplanner-frontend \
  --index-document frontend_sample.html \
  --error-document error.html

# Set public read policy
aws s3api put-bucket-policy \
  --bucket travelplanner-frontend \
  --policy '{
    "Version": "2012-10-17",
    "Statement": [{
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::travelplanner-frontend/*"
    }]
  }'
```

#### 4. Setup RDS PostgreSQL
```bash
# Create DB subnet group
aws rds create-db-subnet-group \
  --db-subnet-group-name travelplanner-subnet \
  --db-subnet-group-description "Travel Planner DB Subnet" \
  --subnet-ids subnet-xxxxx subnet-yyyyy

# Create PostgreSQL instance
aws rds create-db-instance \
  --db-instance-identifier travelplanner-db \
  --db-instance-class db.t3.micro \
  --engine postgres \
  --engine-version 15.4 \
  --master-username admin \
  --master-user-password 'YourSecurePassword123!' \
  --allocated-storage 20 \
  --storage-encrypted \
  --vpc-security-group-ids sg-xxxxx \
  --db-subnet-group-name travelplanner-subnet \
  --backup-retention-period 7 \
  --preferred-backup-window "03:00-04:00" \
  --tags Key=Environment,Value=Production
```

#### 5. Setup ElastiCache Redis
```bash
# Create Redis cluster
aws elasticache create-cache-cluster \
  --cache-cluster-id travelplanner-cache \
  --cache-node-type cache.t3.micro \
  --engine redis \
  --num-cache-nodes 1 \
  --cache-subnet-group-name travelplanner-subnet \
  --security-group-ids sg-xxxxx
```

#### 6. Deploy API with ECS Fargate

**Create Dockerfile:**
```dockerfile
# Dockerfile
FROM node:18-alpine

WORKDIR /app

# Copy package files
COPY package*.json ./
RUN npm ci --only=production

# Copy application code
COPY . .

# Expose port
EXPOSE 3000

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=40s \
  CMD node healthcheck.js || exit 1

# Run application
CMD ["node", "server.js"]
```

**Deploy to ECR & ECS:**
```bash
# Create ECR repository
aws ecr create-repository --repository-name travelplanner-api

# Build and push Docker image
aws ecr get-login-password --region us-east-1 | \
  docker login --username AWS --password-stdin <account-id>.dkr.ecr.us-east-1.amazonaws.com

docker build -t travelplanner-api .
docker tag travelplanner-api:latest <account-id>.dkr.ecr.us-east-1.amazonaws.com/travelplanner-api:latest
docker push <account-id>.dkr.ecr.us-east-1.amazonaws.com/travelplanner-api:latest

# Create ECS cluster
aws ecs create-cluster --cluster-name travelplanner-cluster

# Create task definition (see task-definition.json below)
aws ecs register-task-definition --cli-input-json file://task-definition.json

# Create service
aws ecs create-service \
  --cluster travelplanner-cluster \
  --service-name travelplanner-api \
  --task-definition travelplanner-api:1 \
  --desired-count 2 \
  --launch-type FARGATE \
  --network-configuration "awsvpcConfiguration={subnets=[subnet-xxxxx],securityGroups=[sg-xxxxx],assignPublicIp=ENABLED}"
```

**task-definition.json:**
```json
{
  "family": "travelplanner-api",
  "networkMode": "awsvpc",
  "requiresCompatibilities": ["FARGATE"],
  "cpu": "512",
  "memory": "1024",
  "containerDefinitions": [{
    "name": "api",
    "image": "<account-id>.dkr.ecr.us-east-1.amazonaws.com/travelplanner-api:latest",
    "portMappings": [{
      "containerPort": 3000,
      "protocol": "tcp"
    }],
    "environment": [
      {"name": "NODE_ENV", "value": "production"},
      {"name": "PORT", "value": "3000"}
    ],
    "secrets": [
      {"name": "DATABASE_URL", "valueFrom": "arn:aws:secretsmanager:us-east-1:xxx:secret:db-url"},
      {"name": "REDIS_URL", "valueFrom": "arn:aws:secretsmanager:us-east-1:xxx:secret:redis-url"},
      {"name": "JWT_SECRET", "valueFrom": "arn:aws:secretsmanager:us-east-1:xxx:secret:jwt"}
    ],
    "logConfiguration": {
      "logDriver": "awslogs",
      "options": {
        "awslogs-group": "/ecs/travelplanner-api",
        "awslogs-region": "us-east-1",
        "awslogs-stream-prefix": "ecs"
      }
    }
  }]
}
```

#### 7. Setup CloudFront CDN
```bash
# Create CloudFront distribution
aws cloudfront create-distribution --distribution-config '{
  "CallerReference": "travelplanner-'$(date +%s)'",
  "Comment": "Travel Planner CDN",
  "DefaultRootObject": "frontend_sample.html",
  "Origins": {
    "Quantity": 2,
    "Items": [
      {
        "Id": "S3-frontend",
        "DomainName": "travelplanner-frontend.s3.amazonaws.com",
        "S3OriginConfig": {
          "OriginAccessIdentity": ""
        }
      },
      {
        "Id": "ALB-api",
        "DomainName": "travelplanner-alb-xxxxx.us-east-1.elb.amazonaws.com",
        "CustomOriginConfig": {
          "HTTPPort": 80,
          "HTTPSPort": 443,
          "OriginProtocolPolicy": "https-only"
        }
      }
    ]
  },
  "DefaultCacheBehavior": {
    "TargetOriginId": "S3-frontend",
    "ViewerProtocolPolicy": "redirect-to-https",
    "MinTTL": 0,
    "MaxTTL": 31536000,
    "DefaultTTL": 86400,
    "Compress": true
  },
  "CacheBehaviors": {
    "Quantity": 1,
    "Items": [{
      "PathPattern": "/api/*",
      "TargetOriginId": "ALB-api",
      "ViewerProtocolPolicy": "https-only",
      "MinTTL": 0
    }]
  },
  "Enabled": true
}'
```

#### 8. Configure Route 53 DNS
```bash
# Create hosted zone (if needed)
aws route53 create-hosted-zone \
  --name travelplanner.com \
  --caller-reference $(date +%s)

# Create A record pointing to CloudFront
aws route53 change-resource-record-sets \
  --hosted-zone-id Z1234567890ABC \
  --change-batch '{
    "Changes": [{
      "Action": "CREATE",
      "ResourceRecordSet": {
        "Name": "www.travelplanner.com",
        "Type": "A",
        "AliasTarget": {
          "HostedZoneId": "Z2FDTNDATAQYW2",
          "DNSName": "d1234567890.cloudfront.net",
          "EvaluateTargetHealth": false
        }
      }
    }]
  }'
```

---

## Option 2: Vercel (Easiest - Serverless)

### Best For
- Quick prototypes
- Small to medium traffic
- Frontend-heavy applications

### Cost
- **Hobby**: Free (100GB bandwidth/month)
- **Pro**: $20/month (1TB bandwidth)
- **Enterprise**: Custom pricing

### Deployment Steps

#### 1. Install Vercel CLI
```bash
npm install -g vercel
```

#### 2. Create Backend API (Node.js/Next.js)

**Project Structure:**
```
travelplanner/
├── api/
│   ├── auth/
│   │   └── google.js
│   ├── itineraries/
│   │   ├── create.js
│   │   └── [id].js
│   └── maps/
│       └── geojson.js
├── public/
│   ├── frontend_sample.html
│   ├── pdf_template.html
│   └── itinerary_data.json
├── package.json
└── vercel.json
```

**vercel.json:**
```json
{
  "version": 2,
  "builds": [
    {
      "src": "api/**/*.js",
      "use": "@vercel/node"
    },
    {
      "src": "public/**",
      "use": "@vercel/static"
    }
  ],
  "routes": [
    {
      "src": "/api/(.*)",
      "dest": "/api/$1"
    },
    {
      "src": "/(.*)",
      "dest": "/public/$1"
    }
  ],
  "env": {
    "DATABASE_URL": "@database-url",
    "JWT_SECRET": "@jwt-secret",
    "MAPBOX_TOKEN": "@mapbox-token"
  }
}
```

#### 3. Deploy
```bash
cd /Users/ariz/Desktop/WP-ME
vercel login
vercel --prod

# Add environment variables
vercel env add DATABASE_URL production
vercel env add JWT_SECRET production
vercel env add MAPBOX_TOKEN production
```

#### 4. Setup Database (Vercel Postgres)
```bash
# Enable Vercel Postgres
vercel postgres create travelplanner-db

# Connect to database
vercel postgres connect travelplanner-db

# Run migrations
\i schema.sql
```

---

## Option 3: Heroku (Simple PaaS)

### Cost
- **Hobby**: $7/month (1 dyno)
- **Standard**: $25/month (with PostgreSQL)
- **Professional**: $250/month (auto-scaling)

### Deployment Steps

#### 1. Install Heroku CLI
```bash
brew tap heroku/brew && brew install heroku
heroku login
```

#### 2. Create Application
```bash
cd /Users/ariz/Desktop/WP-ME

# Initialize git repository
git init
git add .
git commit -m "Initial commit"

# Create Heroku app
heroku create travelplanner-prod

# Add PostgreSQL
heroku addons:create heroku-postgresql:standard-0

# Add Redis
heroku addons:create heroku-redis:premium-0
```

#### 3. Configure Environment
```bash
heroku config:set NODE_ENV=production
heroku config:set JWT_SECRET=$(openssl rand -base64 32)
heroku config:set MAPBOX_TOKEN=your_token_here
heroku config:set GOOGLE_CLIENT_ID=your_client_id
heroku config:set TWILIO_ACCOUNT_SID=your_sid
heroku config:set STRIPE_SECRET_KEY=your_key
```

#### 4. Create Procfile
```procfile
# Procfile
web: node server.js
worker: node worker.js
release: node migrate.js
```

#### 5. Deploy
```bash
git push heroku main

# Scale dynos
heroku ps:scale web=2 worker=1

# View logs
heroku logs --tail
```

---

## Option 4: DigitalOcean App Platform

### Cost
- **Basic**: $5/month (1 container)
- **Professional**: $12/month (with database)
- **Production**: $50+/month (auto-scaling)

### Deployment via UI

1. **Go to**: https://cloud.digitalocean.com/apps
2. **Click**: "Create App"
3. **Connect**: GitHub repository
4. **Configure**:
   - Name: `travelplanner-api`
   - Region: `NYC3`
   - Branch: `main`
   - Build Command: `npm install && npm run build`
   - Run Command: `npm start`
   - Port: `3000`

5. **Add Database**:
   - Type: PostgreSQL
   - Plan: Basic ($15/month)
   - Version: 15

6. **Add Redis**:
   - Type: Redis
   - Plan: Basic ($15/month)

7. **Environment Variables**:
   ```
   DATABASE_URL=${db.DATABASE_URL}
   REDIS_URL=${redis.REDIS_URL}
   JWT_SECRET=your_secret_here
   MAPBOX_TOKEN=your_token
   ```

8. **Deploy**: Click "Create Resources"

---

## Option 5: Docker Compose (Self-Hosted)

### Best For
- Full control
- On-premise deployment
- Cost-effective at scale

### docker-compose.yml
```yaml
version: '3.8'

services:
  # PostgreSQL Database
  postgres:
    image: postgres:15-alpine
    container_name: travelplanner-db
    environment:
      POSTGRES_USER: travelplanner
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_DB: travelplanner
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./schema.sql:/docker-entrypoint-initdb.d/schema.sql
    ports:
      - "5432:5432"
    restart: unless-stopped

  # Redis Cache
  redis:
    image: redis:7-alpine
    container_name: travelplanner-cache
    command: redis-server --requirepass ${REDIS_PASSWORD}
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    restart: unless-stopped

  # API Server
  api:
    build: .
    container_name: travelplanner-api
    environment:
      NODE_ENV: production
      PORT: 3000
      DATABASE_URL: postgresql://travelplanner:${DB_PASSWORD}@postgres:5432/travelplanner
      REDIS_URL: redis://:${REDIS_PASSWORD}@redis:6379
      JWT_SECRET: ${JWT_SECRET}
      MAPBOX_TOKEN: ${MAPBOX_TOKEN}
      GOOGLE_CLIENT_ID: ${GOOGLE_CLIENT_ID}
      TWILIO_ACCOUNT_SID: ${TWILIO_ACCOUNT_SID}
      STRIPE_SECRET_KEY: ${STRIPE_SECRET_KEY}
    ports:
      - "3000:3000"
    depends_on:
      - postgres
      - redis
    restart: unless-stopped

  # Nginx Reverse Proxy
  nginx:
    image: nginx:alpine
    container_name: travelplanner-proxy
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
      - ./public:/usr/share/nginx/html:ro
      - ./ssl:/etc/nginx/ssl:ro
    ports:
      - "80:80"
      - "443:443"
    depends_on:
      - api
    restart: unless-stopped

volumes:
  postgres_data:
  redis_data:
```

### .env File
```bash
# .env
DB_PASSWORD=your_secure_password_here
REDIS_PASSWORD=another_secure_password
JWT_SECRET=$(openssl rand -base64 32)
MAPBOX_TOKEN=pk.xxxxx
GOOGLE_CLIENT_ID=xxxxx.apps.googleusercontent.com
TWILIO_ACCOUNT_SID=ACxxxxx
TWILIO_AUTH_TOKEN=xxxxx
STRIPE_SECRET_KEY=sk_live_xxxxx
```

### nginx.conf
```nginx
events {
    worker_connections 1024;
}

http {
    upstream api {
        server api:3000;
    }

    # Redirect HTTP to HTTPS
    server {
        listen 80;
        server_name travelplanner.com www.travelplanner.com;
        return 301 https://$server_name$request_uri;
    }

    # HTTPS Server
    server {
        listen 443 ssl http2;
        server_name travelplanner.com www.travelplanner.com;

        ssl_certificate /etc/nginx/ssl/fullchain.pem;
        ssl_certificate_key /etc/nginx/ssl/privkey.pem;
        ssl_protocols TLSv1.2 TLSv1.3;
        ssl_ciphers HIGH:!aNULL:!MD5;

        # Security headers
        add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
        add_header X-Frame-Options "SAMEORIGIN" always;
        add_header X-Content-Type-Options "nosniff" always;
        add_header Content-Security-Policy "default-src 'self'; script-src 'self' 'unsafe-inline' https://api.mapbox.com; style-src 'self' 'unsafe-inline'; img-src 'self' data: https:; connect-src 'self' https://api.mapbox.com;" always;

        # API routes
        location /api/ {
            proxy_pass http://api;
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection 'upgrade';
            proxy_set_header Host $host;
            proxy_cache_bypass $http_upgrade;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }

        # Static files
        location / {
            root /usr/share/nginx/html;
            try_files $uri $uri/ /frontend_sample.html;
            expires 1d;
            add_header Cache-Control "public, immutable";
        }

        # Health check
        location /health {
            access_log off;
            return 200 "healthy\n";
            add_header Content-Type text/plain;
        }
    }
}
```

### Deploy with Docker Compose
```bash
cd /Users/ariz/Desktop/WP-ME

# Start services
docker-compose up -d

# View logs
docker-compose logs -f

# Scale API instances
docker-compose up -d --scale api=3

# Stop services
docker-compose down
```

---

## Database Schema Setup

### schema.sql
```sql
-- schema.sql
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
CREATE EXTENSION IF NOT EXISTS "postgis";

-- Users table
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    email VARCHAR(255) UNIQUE NOT NULL,
    phone VARCHAR(20) UNIQUE,
    google_id VARCHAR(255) UNIQUE,
    password_hash VARCHAR(255),
    name VARCHAR(255),
    profile_picture TEXT,
    language_preference VARCHAR(10) DEFAULT 'en',
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW(),
    last_login TIMESTAMP,
    is_active BOOLEAN DEFAULT TRUE
);

-- Itineraries table
CREATE TABLE itineraries (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    session_id VARCHAR(255),
    title VARCHAR(255) NOT NULL,
    destination_country VARCHAR(100),
    destination_cities TEXT[],
    start_date DATE NOT NULL,
    end_date DATE NOT NULL,
    days INTEGER NOT NULL,
    traveler_type VARCHAR(50),
    budget_tier VARCHAR(20) DEFAULT 'medium',
    budget_amount DECIMAL(10, 2),
    currency VARCHAR(3) DEFAULT 'USD',
    data JSONB NOT NULL,
    geojson JSONB,
    pdf_url TEXT,
    is_public BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW(),
    deleted_at TIMESTAMP
);

-- Indexes
CREATE INDEX idx_itineraries_user_id ON itineraries(user_id);
CREATE INDEX idx_itineraries_dates ON itineraries(start_date, end_date);
CREATE INDEX idx_itineraries_destination ON itineraries(destination_country);
CREATE INDEX idx_itineraries_data ON itineraries USING GIN(data);

-- Sponsored content table
CREATE TABLE sponsored_content (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    partner_name VARCHAR(255) NOT NULL,
    content_type VARCHAR(50) NOT NULL,
    title VARCHAR(255) NOT NULL,
    description TEXT,
    rating DECIMAL(2, 1),
    price_usd DECIMAL(10, 2),
    location_country VARCHAR(100),
    location_city VARCHAR(100),
    location GEOGRAPHY(POINT),
    url TEXT NOT NULL,
    image_url TEXT,
    is_active BOOLEAN DEFAULT TRUE,
    priority INTEGER DEFAULT 0,
    created_at TIMESTAMP DEFAULT NOW(),
    expires_at TIMESTAMP
);

-- Analytics table
CREATE TABLE analytics_events (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    event_type VARCHAR(50) NOT NULL,
    user_id UUID REFERENCES users(id) ON DELETE SET NULL,
    itinerary_id UUID REFERENCES itineraries(id) ON DELETE CASCADE,
    sponsored_content_id UUID REFERENCES sponsored_content(id) ON DELETE SET NULL,
    metadata JSONB,
    ip_address INET,
    user_agent TEXT,
    created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_analytics_event_type ON analytics_events(event_type);
CREATE INDEX idx_analytics_created_at ON analytics_events(created_at);

-- Sessions table (for rate limiting)
CREATE TABLE sessions (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    token_hash VARCHAR(255) NOT NULL,
    refresh_token_hash VARCHAR(255),
    expires_at TIMESTAMP NOT NULL,
    created_at TIMESTAMP DEFAULT NOW(),
    ip_address INET,
    user_agent TEXT
);

CREATE INDEX idx_sessions_token ON sessions(token_hash);
CREATE INDEX idx_sessions_expires ON sessions(expires_at);
```

---

## Environment Variables Checklist

```bash
# Database
DATABASE_URL=postgresql://user:pass@host:5432/dbname
REDIS_URL=redis://:password@host:6379

# Authentication
JWT_SECRET=your-256-bit-secret
JWT_EXPIRES_IN=1h
REFRESH_TOKEN_EXPIRES_IN=30d

# OAuth
GOOGLE_CLIENT_ID=xxxxx.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=xxxxx
GOOGLE_REDIRECT_URI=https://yourapp.com/api/auth/google/callback

# Twilio (SMS OTP)
TWILIO_ACCOUNT_SID=ACxxxxx
TWILIO_AUTH_TOKEN=xxxxx
TWILIO_PHONE_NUMBER=+1234567890

# Stripe
STRIPE_SECRET_KEY=sk_live_xxxxx
STRIPE_WEBHOOK_SECRET=whsec_xxxxx

# Mapbox
MAPBOX_TOKEN=pk.xxxxx

# AWS S3
AWS_ACCESS_KEY_ID=AKIAxxxxx
AWS_SECRET_ACCESS_KEY=xxxxx
AWS_REGION=us-east-1
AWS_S3_BUCKET=travelplanner-itineraries

# App Configuration
NODE_ENV=production
PORT=3000
FRONTEND_URL=https://travelplanner.com
API_URL=https://api.travelplanner.com

# Rate Limiting
RATE_LIMIT_WINDOW_MS=900000
RATE_LIMIT_MAX_REQUESTS=100

# Monitoring
SENTRY_DSN=https://xxxxx@sentry.io/xxxxx
DATADOG_API_KEY=xxxxx
```

---

## SSL Certificate Setup (Let's Encrypt)

```bash
# Install certbot
brew install certbot

# Get certificate (standalone mode)
sudo certbot certonly --standalone \
  -d travelplanner.com \
  -d www.travelplanner.com \
  --email admin@travelplanner.com \
  --agree-tos

# Certificates will be in:
# /etc/letsencrypt/live/travelplanner.com/fullchain.pem
# /etc/letsencrypt/live/travelplanner.com/privkey.pem

# Auto-renewal (add to crontab)
0 0 1 * * certbot renew --quiet
```

---

## Monitoring Setup

### 1. Datadog APM
```bash
# Install Datadog agent
DD_API_KEY=xxxxx DD_SITE="datadoghq.com" \
  bash -c "$(curl -L https://s3.amazonaws.com/dd-agent/scripts/install_script.sh)"

# Configure Node.js APM
npm install --save dd-trace

# In server.js (first line)
require('dd-trace').init({
  hostname: 'travelplanner-api',
  service: 'travelplanner',
  env: 'production'
});
```

### 2. Sentry Error Tracking
```javascript
// Install
npm install --save @sentry/node

// In server.js
const Sentry = require('@sentry/node');
Sentry.init({
  dsn: process.env.SENTRY_DSN,
  environment: process.env.NODE_ENV,
  tracesSampleRate: 0.1
});
```

---

## CI/CD Pipeline (GitHub Actions)

### .github/workflows/deploy.yml
```yaml
name: Deploy to Production

on:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Run tests
        run: npm test
      
      - name: Security scan
        uses: snyk/actions/node@master
        env:
          SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}

  deploy:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v2
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: us-east-1
      
      - name: Login to Amazon ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v1
      
      - name: Build and push Docker image
        env:
          ECR_REGISTRY: ${{ steps.login-ecr.outputs.registry }}
          ECR_REPOSITORY: travelplanner-api
          IMAGE_TAG: ${{ github.sha }}
        run: |
          docker build -t $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG .
          docker push $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG
      
      - name: Update ECS service
        run: |
          aws ecs update-service \
            --cluster travelplanner-cluster \
            --service travelplanner-api \
            --force-new-deployment
```

---

## Load Testing

```bash
# Install k6
brew install k6

# Create load test script
cat > load-test.js << 'EOF'
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  stages: [
    { duration: '2m', target: 100 },
    { duration: '5m', target: 100 },
    { duration: '2m', target: 0 },
  ],
};

export default function () {
  const res = http.get('https://api.travelplanner.com/api/v1/itineraries');
  check(res, { 'status is 200': (r) => r.status === 200 });
  sleep(1);
}
EOF

# Run load test
k6 run load-test.js
```

---

## Quick Start Recommendations

### For Learning/Prototyping:
→ **Vercel** (Free tier, zero config)

### For MVP/Startup:
→ **Heroku** ($50-100/month, easy scaling)

### For Production/Scale:
→ **AWS ECS** ($150-500/month, full control)

### For Self-Hosted:
→ **Docker Compose** on DigitalOcean/Linode ($20-50/month droplet)

---

## Next Steps

1. ✅ Choose hosting platform
2. ✅ Setup domain and DNS
3. ✅ Configure environment variables
4. ✅ Deploy database
5. ✅ Deploy API
6. ✅ Deploy frontend
7. ✅ Setup SSL certificates
8. ✅ Configure monitoring
9. ✅ Run load tests
10. ✅ Setup CI/CD pipeline

**Need help?** Refer to `developer_notes.md` for API integration details and `security_checklist.md` for production hardening.
