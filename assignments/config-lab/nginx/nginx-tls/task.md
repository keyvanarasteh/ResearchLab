# TLS Configuration
**UUID**: `8e52c399-0d85-4aac-9003-913175263f1c`
**Type**: `CONFIG-LAB`
**Category**: `NGINX`

## Mission Objective
Conduct in-depth research and analysis for this configuration/incident. 

### Instructions
1. Provide a technical summary of the issue or configuration directive.
2. Outline the attack vector or risk if misconfigured.
3. Provide a step-by-step hardening or remediation guide.
4. Include any relevant scripts, configurations (e.g. `docker-compose.yml`, `nginx.conf`), or commands used.

---
### 1. Technical Summary
**TLS (Transport Layer Security)** is the successor to SSL and is used to encrypt communication between a web browser and a web server. Hardening TLS in Nginx involves configuring the server to use only the most secure protocols and cipher suites while disabling outdated ones.

Key components in this lab:
- **TLS Protocols:** Enabling TLS 1.2 and 1.3 (the latest and most secure).
- **Cipher Suites:** Selecting strong encryption algorithms (e.g., AES-GCM, ChaCha20).
- **HSTS:** Forcing browsers to only connect via HTTPS.
- **OCSP Stapling:** Improving performance and privacy of certificate revocation checks.

### 2. Attack Vector & Risk Analysis
- **Man-in-the-Middle (MitM):** If TLS is weak or absent, an attacker on the same network can sniff sensitive data (passwords, cookies) in plain text.
- **Protocol Downgrade Attacks:** Attackers can force a server to use old, vulnerable protocols like SSLv3 or TLS 1.0/1.1 (e.g., POODLE or BEAST attacks).
- **Weak Cipher Exploitation:** Using legacy ciphers (like RC4 or 3DES) allows attackers with enough computing power to decrypt the traffic.
- **Risk:** High. Compromised encryption renders all other web application security controls (like authentication) useless.

### 3. Hardening & Remediation Guide

**Step 1: Disable Old Protocols**
Only allow TLS 1.2 and TLS 1.3 in your Nginx configuration:
```nginx
ssl_protocols TLSv1.2 TLSv1.3;
```

**Step 2: Use Strong Cipher Suites**
Prefer ciphers with Forward Secrecy (FS):
```nginx
ssl_prefer_server_ciphers on;
ssl_ciphers 'ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384';
```

**Step 3: Enable HSTS**
Protect users from SSL stripping attacks:
```nginx
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;
```

**Step 4: Generate Strong DH Parameters**
For DHE ciphers, use a 2048-bit or 4096-bit Diffie-Hellman group:
```bash
openssl dhparam -out /etc/nginx/dhparam.pem 2048
```
In Nginx: `ssl_dhparam /etc/nginx/dhparam.pem;`

### 4. Relevant Configurations
**Hardened Nginx SSL Snippet:**
```nginx
server {
    listen 443 ssl http2;
    server_name example.com;

    ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;

    # Protocol & Ciphers
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_prefer_server_ciphers on;
    ssl_ciphers HIGH:!aNULL:!MD5; # Simpler strong default

    # Session Optimization
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 1d;
    ssl_session_tickets off;

    # Security Headers
    add_header X-Frame-Options DENY;
    add_header X-Content-Type-Options nosniff;
    add_header Strict-Transport-Security "max-age=31536000" always;

    location / {
        proxy_pass http://localhost:3000;
    }
}
```

**Testing Tool:**
Always verify your configuration using the **SSL Labs Server Test** (ssllabs.com). Aim for an **A+** rating.

