# Blue-Green Deployment on Single EC2 Instance - Complete Implementation Guide

This guide explains how to implement a sophisticated blue-green deployment strategy on a **single EC2 instance** using nginx as a reverse proxy to alternate between two application versions running on different ports.

## Table of Contents

1. Architecture Overview]
2. Prerequisites (Already in Place)
3. Why This Architecture Works
4. Nginx Configuration Deep Dive
5. CodeBuild Configuration Analysis
6. CodeDeploy Configuration Breakdown
7. Deployment Scripts Explained
8. How the Blue-Green Switch Works
9. File-by-File Implementation
10. Testing and Validation
## Architecture Overview

### Single Instance Blue-Green Strategy

Unlike traditional blue-green deployments that require separate infrastructure, this approach runs **two versions of your application simultaneously** on the same EC2 instance using different ports:

```
Internet → AWS Load Balancer → EC2 Instance → Nginx → Port 8081 (Blue)
                                                    → Port 8082 (Green)

```

**Key Insight**: The "blue" and "green" environments are **processes, not servers**. This dramatically reduces infrastructure costs while maintaining zero-downtime deployments.

### Why This Design is Brilliant

1. **Cost Effective**: Single instance handles both environments
2. **Resource Efficient**: Applications share the same system resources
3. **Network Isolation**: Each version runs on a dedicated port
4. **Instant Switching**: Nginx configuration change takes milliseconds
5. **Rollback Safety**: Previous version remains running until health checks pass

## Prerequisites (Already in Place)

You already have these components configured:

✅ **AWS Load Balancer**: Routes external traffic to your EC2 instance

✅ **CodeBuild Project**: Configured in AWS for building your application

✅ **CodeDeploy Application**: Set up for deploying to your EC2 instance

✅ **CodePipeline**: Orchestrates the build and deployment process

✅ **EC2 Instance**: Running with your Spring Boot application

✅ **Nginx Installed**: Web server ready for configuration

## Why This Architecture Works

### The Port-Based Strategy

**Traditional Problem**: How do you deploy a new version without stopping the current one?

**Our Solution**: Run both versions simultaneously on different ports:

- **Blue Version**: Always runs on port `8081`
- **Green Version**: Always runs on port `8082`
- **Nginx**: Acts as intelligent traffic director

### The Nginx Magic

Nginx becomes your **traffic control tower**. It doesn't know or care which version is "newer" - it simply routes traffic to whichever port is marked as "active" in its configuration.

**Critical Design Decision**: We use a separate configuration file (`active_upstream.conf`) that contains only one line - the current active environment. This makes switching atomic and bulletproof.

## Nginx Configuration Deep Dive

### 1. Main Configuration File

**Location**: `/etc/nginx/conf.d/ecommerce-app.conf`

```
# Define upstream servers for each environment
upstream blue {
    server 127.0.0.1:8081; # Blue version always on 8081
}

upstream green {
    server 127.0.0.1:8082; # Green version always on 8082
}

server {
    listen 80 default_server;
    server_name _;

    # Security: Only allow VPC traffic
    allow 10.0.0.0/16;
    deny all;

    # Dynamic upstream selection - THE MAGIC HAPPENS HERE
    include /etc/nginx/snippets/active_upstream.conf;

    # Dedicated health check endpoint
    location /health {
        proxy_pass http://$active_upstream/actuator/health;
        proxy_set_header Host $host;
        proxy_connect_timeout 2s;
        proxy_read_timeout 2s;
        access_log off; # Don't log health checks
    }

    # All other traffic goes to active upstream
    location / {
        proxy_pass http://$active_upstream;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

```

### 2. Active Upstream Controller

**Location**: `/etc/nginx/snippets/active_upstream.conf`

```
# This single line controls all traffic routing
set $active_upstream green;

```

### Why This Configuration is Genius

1. **Separation of Concerns**: Main config never changes, only the active upstream file
2. **Atomic Switching**: Changing one line and reloading nginx takes milliseconds
3. **Health Check Isolation**: Dedicated endpoint for deployment validation
4. **Security First**: VPC-only access prevents external attacks
5. **Variable-Based Routing**: `$active_upstream` dynamically resolves to blue/green

**The Magic**: When nginx reads `set $active_upstream green;`, it automatically routes all traffic to the `green` upstream (port 8082). Change it to `blue` and reload - instant traffic switch to port 8081.

## CodeBuild Configuration Analysis

### buildspec.yml Breakdown

```yaml
version: 0.2

phases:
  install:
    runtime-versions:
      java: corretto21  # Amazon's OpenJDK distribution

  pre_build:
    commands:
      # Clean any previous build artifacts
      - echo ">>> Cleaning project..."
      - ./gradlew clean

      # CREATE ENVIRONMENT FILE - Critical for deployment
      - echo ">>> Creating .env file..."
      - echo "DB_URL=${DB_URL}" > .env
      - echo "DB_PASSWORD=${DB_PASSWORD}" >> .env
      - echo "DB_USER=${DB_USER}" >> .env
      - echo "TOKEN_SECRET_KEY=${TOKEN_SECRET_KEY}" >> .env
      - echo "TOKEN_EXPIRE_LENGTH=${TOKEN_EXPIRE_LENGTH}" >> .env
      - echo "STRIPE_SECRET_KEY=${STRIPE_SECRET_KEY}" >> .env
      - echo "STRIPE_PAYMENT_URL=${STRIPE_PAYMENT_URL}" >> .env
      - echo "ACTIVE_PROFILE=${ACTIVE_PROFILE}" >> .env
      - echo "MAIL_HOST=${MAIL_HOST}" >> .env
      - echo "MAIL_PORT=${MAIL_PORT}" >> .env
      - echo "MAIL_USERNAME=${MAIL_USERNAME}" >> .env
      - echo "MAIL_PASSWORD=\"${MAIL_PASSWORD}\"" >> .env

  build:
    commands:
      # Build executable JAR
      - echo ">>> Building jar..."
      - ./gradlew bootJar --no-daemon

  post_build:
    commands:
      - echo ">>> Build completed. Packaging for deployment..."

artifacts:
  files:
    - .env                    # Environment variables
    - build/libs/*.jar        # Application JAR
    - appspec.yml            # CodeDeploy instructions
    - scripts/**/*           # Deployment scripts

```

### Key Design Decisions Explained

**Environment File Strategy**: Instead of baking secrets into the JAR, we create a `.env` file during build. This allows:

- **Security**: Secrets stay in CodeBuild environment variables
- **Flexibility**: Same JAR can run in different environments
- **Runtime Loading**: Application loads config at startup

**Artifact Selection**: We only package what's needed for deployment:

- Application JAR (the actual code)
- Environment configuration
- Deployment instructions
- Execution scripts

## CodeDeploy Configuration Breakdown

### appspec.yml Analysis

```yaml
version: 0.0
os: linux
file_exists_behavior: OVERWRITE  # Replace existing files

files:
  - source: /          # Everything from build artifacts
    destination: /home/ubuntu/app  # Deploy to app directory

hooks:
  BeforeInstall:
    - location: scripts/[cleanup.sh](http://cleanup.sh/)
      timeout: 300
      runas: ubuntu    # Run as non-root for security

  AfterInstall:
    - location: scripts/after_install.sh
      timeout: 60
      runas: ubuntu

  ApplicationStart:
    - location: scripts/deploy_blue_green.sh
      timeout: 300     # Allow time for health checks
      runas: ubuntu

```

### Deployment Lifecycle Explained

**Phase 1 - BeforeInstall**: Prepare the environment

- Clean old artifacts
- Ensure directory structure exists
- Set proper permissions

**Phase 2 - AfterInstall**: Configure new deployment

- Fix file ownership
- Make scripts executable
- Prepare for application start

**Phase 3 - ApplicationStart**: Execute blue-green deployment

- Determine current active environment
- Start new application version
- Perform health checks
- Switch traffic if healthy

**Critical Timing**: The 300-second timeout for ApplicationStart allows for:

- 60 seconds application startup
- 100 seconds for 10 health check attempts
- 140 seconds buffer for system operations

## Deployment Scripts Explained

### 1. cleanup.sh - Environment Preparation

```bash
#!/bin/bash

# Ensure app directory structure exists
mkdir -p /home/ubuntu/app
mkdir -p /home/ubuntu/app/scripts

# Remove old JAR files to prevent conflicts
find /home/ubuntu/app -maxdepth 1 -type f -name "*.jar" -delete

# Set secure permissions
sudo chown -R ubuntu:ubuntu /home/ubuntu/app
sudo chmod -R u+rwX /home/ubuntu/app

```

**Purpose**: Creates a clean slate for deployment. The `find` command is crucial - it prevents multiple JAR files from causing confusion in the deployment script.

### 2. after_install.sh - File Permissions

```bash
#!/bin/bash

echo ">>> [BeforeInstall] Fixing ownership..."
sudo chown -R ubuntu:ubuntu /home/ubuntu/app

echo ">>> [AfterInstall] Setting permissions for jar..."
chmod +x /home/ubuntu/app/build/libs/*.jar

echo ">>> [AfterInstall] Setting execute permissions for all scripts..."
chmod +x /home/ubuntu/app/scripts/*.sh

```

**Purpose**: Ensures all files have correct permissions. The JAR file needs execute permissions to run with `java -jar`.

### 3. deploy_blue_green.sh - The Heart of the System

This is the most critical script. Let's break it down section by section:

### Environment Setup

```bash
#!/bin/bash
set -euo pipefail  # Strict error handling

APP_DIR="/home/ubuntu/app"

# Load environment variables from build
if [ -f /home/ubuntu/app/.env ]; then
  export $(grep -v '^#' /home/ubuntu/app/.env | xargs)
fi

```

**Design Choice**: `set -euo pipefail` makes the script fail fast on any error. This prevents partial deployments.

### Configuration Constants

```bash
PORT_BLUE=8081
PORT_GREEN=8082
ACTIVE_UPSTREAM_CONFIG="/etc/nginx/snippets/active_upstream.conf"
HEALTH_CHECK_ENDPOINT="/actuator/health"

```

**Why These Ports**:

- **8081/8082**: High ports that don't require root privileges
- **Sequential**: Easy to remember and debug
- **Non-standard**: Avoid conflicts with common services

### Intelligent Color Detection

```bash
PROFILE="${1:-${SPRING_PROFILES_ACTIVE:-prod}}"

if [ ! -f $ACTIVE_UPSTREAM_CONFIG ] || grep -q "blue" $ACTIVE_UPSTREAM_CONFIG; then
    CURRENT_COLOR="blue"
    CURRENT_PORT=$PORT_BLUE
    NEXT_COLOR="green"
    NEXT_PORT=$PORT_GREEN
else
    CURRENT_COLOR="green"
    CURRENT_PORT=$PORT_GREEN
    NEXT_COLOR="blue"
    NEXT_PORT=$PORT_BLUE
fi

```

**The Logic**:

- If config file doesn't exist OR contains "blue" → deploy to green
- Otherwise → deploy to blue
- This ensures we always deploy to the inactive environment

### Application Startup

```bash
JAR_FILE=$(ls /home/ubuntu/app/build/libs/*.jar | head -n 1 || true)
SPRING_OPTS="--spring.profiles.active=${PROFILE} --logging.config=classpath:logback-spring.xml"
JVM_OPTS="-Dserver.port=${NEXT_PORT}"

nohup java ${JVM_OPTS} -jar "${JAR_FILE}" ${SPRING_OPTS} > "${APP_DIR}/app-${NEXT_COLOR}.log" 2>&1 &
NEW_PID=$!

```

**Key Decisions**:

- **nohup**: Keeps application running after script ends
- **Separate logs**: Each environment has its own log file
- **Port override**: JVM system property sets the server port
- **PID tracking**: We save the process ID for later cleanup

### Health Check Loop

```bash
sleep 60  # Wait for application startup

HEALTH_CHECK_URL="http://127.0.0.1:$NEXT_PORT$HEALTH_CHECK_ENDPOINT"

for i in {1..10}; do
    HTTP_CODE=$(curl -s -o /dev/null -w "%{http_code}" $HEALTH_CHECK_URL)
    if [ "$HTTP_CODE" == "200" ]; then
        # SUCCESS - SWITCH TRAFFIC
        echo "set \$active_upstream ${NEXT_COLOR};" | sudo tee "${ACTIVE_UPSTREAM_CONFIG}" >/dev/null
        sudo nginx -t && sudo systemctl reload nginx

        # CLEANUP OLD INSTANCE
        OLD_PID=$(lsof -t -i:$CURRENT_PORT)
        if [ -n "$OLD_PID" ]; then
            kill $OLD_PID
        fi
        exit 0
    fi
    echo "[deploy] health not ready on ${NEXT_PORT} (attempt ${i}/10); retrying..."
    sleep 10
done

# DEPLOYMENT FAILED - CLEANUP
kill "${NEW_PID}" || true
echo "[deploy] ERROR: health checks failed on ${NEXT_PORT}"
exit 1

```

**The Health Check Strategy**:

- **Initial wait**: 60 seconds for Spring Boot startup
- **10 attempts**: With 10-second intervals = 100 seconds total
- **HTTP 200 only**: Any other response code is considered failure
- **Atomic switch**: Update nginx config and reload in single operation
- **Clean failure**: Kill new instance if health checks fail

## How the Blue-Green Switch Works

### The Complete Flow

1. **Deployment Starts**: CodeDeploy runs `deploy_blue_green.sh`
2. **Color Detection**: Script reads nginx config to determine current active environment
    
    ```bash
    # If nginx shows: set $active_upstream blue;
    # Then: CURRENT=blue, NEXT=green, DEPLOY_TO_PORT=8082
    
    ```
    
3. **New Instance Launch**: Application starts on inactive port
    
    ```bash
    # New green instance starts on 8082 while blue (8081) serves traffic
    java -Dserver.port=8082 -jar app.jar
    
    ```
    
4. **Health Validation**: 10 attempts to verify new instance is healthy
    
    ```bash
    curl http://127.0.0.1:8082/actuator/health
    # Must return HTTP 200 to proceed
    
    ```
    
5. **Traffic Switch**: Update nginx configuration atomically
    
    ```bash
    # Change: set $active_upstream blue;
    # To:     set $active_upstream green;
    sudo systemctl reload nginx
    
    ```
    
6. **Old Instance Cleanup**: Terminate the previous version
    
    ```bash
    kill <PID_OF_PORT_8081>
    
    ```
    

### What Makes This Bulletproof

**Atomic Operations**: Each critical step is atomic - either succeeds completely or fails safely

**Health-First Approach**: Traffic never switches to an unhealthy instance

**Graceful Failure**: If anything goes wrong, new instance is killed and old one continues serving

**Zero Downtime**: At no point is there a gap in service availability

## File-by-File Implementation

Let's implement this step by step on your existing system:

### Step 1: Configure Nginx

Create the main nginx configuration:

```bash
sudo tee /etc/nginx/conf.d/ecommerce-app.conf > /dev/null <<'EOF'
upstream blue {
    server 127.0.0.1:8081;
}

upstream green {
    server 127.0.0.1:8082;
}

server {
    listen 80 default_server;
    server_name _;

    allow 10.0.0.0/16;
    deny all;

    include /etc/nginx/snippets/active_upstream.conf;

    location /health {
        proxy_pass http://$active_upstream/actuator/health;
        proxy_set_header Host $host;
        proxy_connect_timeout 2s;
        proxy_read_timeout 2s;
        access_log off;
    }

    location / {
        proxy_pass http://$active_upstream;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
EOF

```

### Step 2: Create Active Upstream File

```bash
sudo mkdir -p /etc/nginx/snippets
sudo tee /etc/nginx/snippets/active_upstream.conf > /dev/null <<'EOF'
set $active_upstream green;
EOF

```

### Step 3: Remove Default Nginx Site

```bash
sudo rm -f /etc/nginx/sites-enabled/default
sudo nginx -t
sudo systemctl reload nginx

```

### Step 4: Add Files to Your Project Repository

In your project root, create these files:

**buildspec.yml** (already shown above)

**appspec.yml** (already shown above)

**scripts/cleanup.sh**:

```bash
#!/bin/bash

mkdir -p /home/ubuntu/app
mkdir -p /home/ubuntu/app/scripts

find /home/ubuntu/app -maxdepth 1 -type f -name "*.jar" -delete

sudo chown -R ubuntu:ubuntu /home/ubuntu/app
sudo chmod -R u+rwX /home/ubuntu/app

```

**scripts/after_install.sh**:

```bash
#!/bin/bash

echo ">>> [BeforeInstall] Fixing ownership..."
sudo chown -R ubuntu:ubuntu /home/ubuntu/app

echo ">>> [AfterInstall] Setting permissions for jar..."
chmod +x /home/ubuntu/app/build/libs/*.jar

echo ">>> [AfterInstall] Setting execute permissions for all scripts..."
chmod +x /home/ubuntu/app/scripts/*.sh

```

**scripts/deploy_blue_green.sh** (full script shown above)

### Step 5: Make Scripts Executable

```bash
chmod +x scripts/*.sh

```

### Step 6: Commit and Push

```bash
git add .
git commit -m "Add blue-green deployment configuration"
git push origin main

```

## Testing and Validation

### Initial Setup Verification

1. **Check Nginx Configuration**:
    
    ```bash
    sudo nginx -t
    curl -I http://localhost/health
    
    ```
    
2. **Verify Current State**:
    
    ```bash
    cat /etc/nginx/snippets/active_upstream.conf
    # Should show: set $active_upstream green;
    
    ```
    
3. **Check Process Ports**:
    
    ```bash
    sudo lsof -i :8081
    sudo lsof -i :8082
    # One should be active, other should be empty
    
    ```
    

### Deployment Testing

1. **Trigger Pipeline**: Push a change to trigger your CodePipeline
2. **Monitor Deployment**:
    
    ```bash
    # Watch deployment logs
    tail -f /home/ubuntu/app/app-*.log
    
    # Check active processes
    ps aux | grep java
    
    ```
    
3. **Verify Switch**:
    
    ```bash
    # Check which upstream is active
    cat /etc/nginx/snippets/active_upstream.conf
    
    # Test health endpoint
    curl http://localhost/health
    
    ```
    

### Advanced Testing

**Simulate Deployment Failure**:

1. Modify your application to fail health checks
2. Deploy and verify that traffic doesn't switch
3. Confirm old version continues serving requests

**Load Testing During Deployment**:

1. Run continuous requests: `while true; do curl http://localhost/; sleep 1; done`
2. Deploy new version
3. Verify zero failed requests during switch

This implementation provides a robust, cost-effective blue-green deployment strategy that works perfectly on a single EC2 instance while maintaining enterprise-grade reliability and zero-downtime deployments.