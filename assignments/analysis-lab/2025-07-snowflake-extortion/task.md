# Analysis Lab Case Study: SNOWFLAKE EXTORTION
**UUID**: `8cd95f1c-de49-4c3e-a0fb-d46ca30b2bfd`
**Type**: `ANALYSIS-LAB`

## Mission Objective
Conduct in-depth research and analysis for this configuration/incident. 

### Instructions
1. Provide a technical summary of the issue or configuration directive.
2. Outline the attack vector or risk if misconfigured.
3. Provide a step-by-step hardening or remediation guide.
4. Include any relevant scripts, configurations (e.g. `docker-compose.yml`, `nginx.conf`), or commands used.

---
### 1. Technical Summary
The **Snowflake Extortion** campaign was a widespread cyberattack targeting hundreds of Snowflake customers (including major firms like Ticketmaster and AT&T). This was not a breach of Snowflake's core cloud infrastructure, but rather a massive **Credential Stuffing** campaign.

Attackers used credentials stolen by "Info-stealer" malware (like Lumma or Vidar) from employees' personal computers to log into corporate Snowflake instances that lacked Multi-Factor Authentication (MFA). Once inside, they used a custom tool named "FrostyGo" to automate the exfiltration of massive amounts of sensitive data.

### 2. Attack Vector & Risk Analysis
- **Credential Stuffing:** Attackers used a list of usernames and passwords harvested from previous malware infections on various user devices.
- **MFA Bypass (Lack of MFA):** The primary vector was the absence of MFA on administrative or high-privilege accounts. Snowflake did not enforce MFA by default at the time of the attack.
- **Automated Exfiltration:** Using the "FrostyGo" utility, attackers bypassed traditional monitoring and exported terabytes of data directly to cloud storage buckets (S3/Azure Blob).
- **Extortion:** After stealing the data, the attackers demanded ransoms ranging from $300,000 to $5 million, threatening to leak the sensitive customer data if not paid.
- **Risk:** Critical. This incident highlighted how a single weak account can compromise the data of millions of end-users.

### 3. Hardening & Remediation Guide
To prevent credential-based extortion in cloud data platforms, implement these controls:

**Step 1: Mandatory Multi-Factor Authentication (MFA)**
Enforce MFA for ALL users across the Snowflake organization. Use hardware keys (YubiKey) or TOTP apps instead of SMS-based MFA.
```sql
-- Snowflake command to check MFA status
SELECT * FROM SNOWFLAKE.ACCOUNT_USAGE.USERS WHERE EXTERNALLY_MANAGED = 'FALSE' AND HAS_MFA = 'FALSE';
```

**Step 2: Network Policies (Allow-listing)**
Restrict access to the Snowflake instance to known corporate IP ranges and VPN exit points.
```sql
CREATE NETWORK POLICY corporate_only 
ALLOWED_IP_LIST = ('192.168.1.0/24', '10.0.0.0/8');
```

**Step 3: Short-Lived Session Tokens**
Reduce the session timeout to the minimum required for business operations (e.g., 4 hours) to limit the window of opportunity for an attacker using a stolen session token.

**Step 4: Anomaly Detection**
Set up "Resource Monitors" and alerts for unusual data export volumes or logins from unexpected geographic locations.

### 4. Relevant Configurations
**Incident Response Checklist:**
- **Rotate Credentials:** Immediately rotate all passwords and service account keys.
- **Revoke Active Sessions:** Force-logout all users to invalidate potentially stolen session tokens.
- **Audit Access Logs:** Review `LOGIN_HISTORY` for unusual patterns.

**Security Monitoring Query:**
```sql
-- Identify large data exports
SELECT QUERY_TEXT, USER_NAME, EXECUTION_STATUS, DATA_SCANNED 
FROM TABLE(INFORMATION_SCHEMA.QUERY_HISTORY())
WHERE QUERY_TEXT ILIKE '%COPY INTO%'
ORDER BY DATA_SCANNED DESC;
```

