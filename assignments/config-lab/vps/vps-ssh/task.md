# SSH Hardening & Fail2Ban
**UUID**: `778da45a-5c12-4af2-b90b-30005074c9b9`
**Type**: `CONFIG-LAB`
**Category**: `VPS`

## Mission Objective
Conduct in-depth research and analysis for this configuration/incident. 

### Instructions
1. Provide a technical summary of the issue or configuration directive.
2. Outline the attack vector or risk if misconfigured.
3. Provide a step-by-step hardening or remediation guide.
4. Include any relevant scripts, configurations (e.g. `docker-compose.yml`, `nginx.conf`), or commands used.

---
### 1. Technical Summary
SSH (Secure Shell) Hardening involves securing the remote access gateway to a Linux server. By default, SSH is often open on port 22 with password authentication enabled, making it a prime target for automated attacks. 

Key technologies used in this lab:
- **SSH Key Pair Authentication:** Uses cryptographic keys (Public/Private) instead of vulnerable passwords.
- **SSHD Configuration:** Modifying the SSH daemon settings to restrict access.
- **Fail2Ban:** An intrusion prevention framework that monitors log files (e.g., `/var/log/auth.log`) and bans IP addresses that show malicious signs like too many password failures.

### 2. Attack Vector & Risk Analysis
SSH is one of the most attacked services on the internet:
- **Brute Force & Dictionary Attacks:** Bots continuously try thousands of common passwords to gain entry.
- **Credential Stuffing:** Using leaked passwords from other breaches to try and access the server.
- **Root Hijacking:** If `PermitRootLogin` is enabled, an attacker only needs to guess one password to have total control over the system.
- **Risk:** Successful exploitation leads to full server compromise, data theft, or the server being used as a node in a botnet.

### 3. Hardening & Remediation Guide

**Step 1: Use SSH Keys**
Disable passwords and use keys. Generate a key on your local machine:
```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
ssh-copy-id user@your_server_ip
```

**Step 2: Harden SSH Configuration**
Edit `/etc/ssh/sshd_config` with these secure settings:
```nginx
# Disable Root Login
PermitRootLogin no

# Disable Password Authentication (Only use Keys)
PasswordAuthentication no

# Change Default Port (Optional but reduces bot noise)
Port 2222

# Limit Login Grace Time
LoginGraceTime 30
```
Restart SSH: `sudo systemctl restart ssh`

**Step 3: Install and Configure Fail2Ban**
```bash
sudo apt install fail2ban
sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
```
Edit `/etc/fail2ban/jail.local` to protect SSH:
```ini
[sshd]
enabled = true
port    = ssh
filter  = sshd
logpath = %(sshd_log)s
maxretry = 3
bantime = 1h
```

### 4. Relevant Configurations
**Complete `jail.local` Example:**
```ini
[DEFAULT]
# Ban hosts for 1 hour after 5 failures
bantime  = 1h
findtime = 10m
maxretry = 5

[sshd]
enabled = true
port = 2222
maxretry = 3
```

**SSHD Security Audit Command:**
To check your current SSH security score:
```bash
ssh-audit your_server_ip
```

