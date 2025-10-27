# Blue/Green Deployment with Nginx Failover

A production-ready Blue/Green deployment system with automatic failover.

## Features
- Zero-downtime deployments
- Automatic failover on service failure
- Chaos testing endpoints
- Header preservation (X-App-Pool, X-Release-Id)

## Quick Start

1. Clone and setup:
```bash
git clone <repository>
cd blue-green-deployment
cp .env.example .env

2. Start services:
``bash
docker-compose up --build

3. Test the system:

``bash
curl http://localhost:8080/version

4. Trigger Chaos on Blue:
bash
curl -X POST "http://localhost:8081/chaos/start?mode=error"

5. Verify Failover to Green:
bash
curl -i http://localhost:8080/version  
# Returns: X-App-Pool: green (automatic failover)

6. Stop Chaos
bash
curl -X POST "http://localhost:8081/chaos/stop"

