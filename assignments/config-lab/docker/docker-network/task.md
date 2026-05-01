# Network Isolation
**UUID**: `1285b698-6853-45a4-b3ad-541f0c062288`
**Type**: `CONFIG-LAB`
**Category**: `DOCKER`

## Mission Objective
Conduct in-depth research and analysis for this configuration/incident. 

### Instructions
1. Provide a technical summary of the issue or configuration directive.
2. Outline the attack vector or risk if misconfigured.
3. Provide a step-by-step hardening or remediation guide.
4. Include any relevant scripts, configurations (e.g. `docker-compose.yml`, `nginx.conf`), or commands used.

---
### 1. Technical Summary
Docker Network Isolation is a security strategy to restrict communication between containers and between containers and the external host/network. By default, Docker uses the `bridge` network where all containers can talk to each other if they know the IP.

Key concepts in this lab:
- **User-Defined Bridge Networks:** Provides better isolation and automatic DNS resolution between containers.
- **Internal Networks:** Networks that have no access to the external world (internet).
- **Network Driver Scopes:** Understanding `bridge`, `host`, and `none` drivers.

### 2. Attack Vector & Risk Analysis
- **Lateral Movement:** If an attacker compromises a web-facing container, they can scan and attack internal database containers on the same network.
- **Container Escape:** While rare, a compromised network stack can be a stepping stone to host exploitation.
- **Data Exfiltration:** Containers with unnecessary internet access can be used to send sensitive data to an external attacker-controlled server.
- **Risk:** Unrestricted flat networks allow a single vulnerability to compromise the entire microservice architecture.

### 3. Hardening & Remediation Guide

**Step 1: Use User-Defined Networks**
Do not use the default `bridge`. Create specific networks for each application tier:
```bash
docker network create frontend-net
docker network create backend-net
```

**Step 2: Implement Multi-Tier Isolation**
Connect containers only to the networks they need. A DB container should never be on the `frontend-net`.

**Step 3: Create Internal-Only Networks**
For backend services that don't need internet:
```bash
docker network create --internal secure-back-net
```

**Step 4: Use the 'none' driver for isolated tasks**
For containers that process sensitive data locally and need zero networking:
```bash
docker run --network none sensitive-task-image
```

### 4. Relevant Configurations
**Secure `docker-compose.yml` Example:**
```yaml
version: '3.8'

services:
  web:
    image: nginx:alpine
    networks:
      - frontend
    ports:
      - "80:80"

  api:
    image: my-api:latest
    networks:
      - frontend
      - backend
    # API acts as a bridge between tiers

  db:
    image: postgres:alpine
    networks:
      - backend
    # DB is NOT accessible from frontend network

networks:
  frontend:
    driver: bridge
  backend:
    internal: true # No internet access for database tier
```

**Network Verification Command:**
To inspect which containers are on a network:
```bash
docker network inspect backend
```

