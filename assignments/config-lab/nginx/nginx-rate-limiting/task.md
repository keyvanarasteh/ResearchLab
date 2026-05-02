# Rate Limiting
**UUID**: `b9dc3e2e-b689-4893-867a-115aaef323f6`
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
Nginx Rate Limiting is a security feature used to control the amount of traffic a user can send to the server within a specific timeframe. It is primarily implemented using the **Leaky Bucket** algorithm, which processes requests at a fixed rate.

In Nginx, this is achieved through two main directives:
- `limit_req_zone`: Defines the shared memory zone that stores the state of IP addresses and their request rates.
- `limit_req`: Applies the defined rate limit to a specific context (HTTP, Server, or Location).

### 2. Attack Vector & Risk Analysis
Without proper Rate Limiting, an Nginx server is exposed to several critical risks:
- **Denial of Service (DoS/DDoS):** An attacker can overwhelm the server with a flood of requests, consuming CPU, memory, and bandwidth, leading to service downtime.
- **Brute Force Attacks:** Attackers can automate thousands of login attempts per second to guess user credentials.
- **Web Scraping:** Competitors or bots can scrape large amounts of data aggressively, impacting legitimate user performance.
- **Resource Exhaustion:** Applications behind Nginx (like PHP-FPM or Node.js) can be crashed by high-frequency requests.

### 3. Hardening & Remediation Guide
To implement effective rate limiting, follow these steps:

**Step 1: Define the Rate Limit Zone**
Add the following to your `nginx.conf` within the `http` block:
```nginx
http {
    # limit_req_zone [key] zone=[name]:[size] rate=[rate];
    limit_req_zone $binary_remote_addr zone=login_limit:10m rate=5r/s;
}
```
*   `$binary_remote_addr`: Uses the client's IP address as the key.
*   `10m`: 10 megabytes of shared memory (can store about 160,000 IP addresses).
*   `5r/s`: Allows 5 requests per second.

**Step 2: Apply the Limit to a Location**
Apply the limit to sensitive endpoints like `/login` or `/api`:
```nginx
server {
    location /login {
        limit_req zone=login_limit burst=10 nodelay;
        proxy_pass http://backend;
    }
}
```
*   `burst=10`: Allows a temporary spike of 10 additional requests.
*   `nodelay`: Processes the burst requests immediately without waiting.

### 4. Relevant Configurations
**Complete `nginx.conf` Snippet:**
```nginx
http {
    # Define rate limiting for the whole site
    limit_req_zone $binary_remote_addr zone=mylimit:10m rate=10r/s;

    # Custom error code for rate limiting
    limit_req_status 429;

    server {
        listen 80;

        location / {
            limit_req zone=mylimit burst=20;
            try_files $uri $uri/ =404;
        }

        # Stricter limit for login page
        location /wp-login.php {
            limit_req zone=mylimit burst=5 nodelay;
            proxy_pass http://php_backend;
        }
    }
}
```

