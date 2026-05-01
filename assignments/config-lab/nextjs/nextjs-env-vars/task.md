# Environment Variables Security
**UUID**: `3b4ff7bb-593f-4d3c-b44e-2c4d65911018`
**Type**: `CONFIG-LAB`
**Category**: `NEXTJS`

## Mission Objective
Conduct in-depth research and analysis for this configuration/incident. 

### Instructions
1. Provide a technical summary of the issue or configuration directive.
2. Outline the attack vector or risk if misconfigured.
3. Provide a step-by-step hardening or remediation guide.
4. Include any relevant scripts, configurations (e.g. `docker-compose.yml`, `nginx.conf`), or commands used.

---
### 1. Technical Summary
Next.js provides a built-in mechanism for handling environment variables. By default, environment variables are only available in the Node.js environment (server-side). However, Next.js allows exposing variables to the browser (client-side) by prefixing them with `NEXT_PUBLIC_`.

Key mechanisms in this lab:
- **Server-Only Variables:** Accessed via `process.env.KEY`. These are safe for secrets like DB URLs or API Keys.
- **Client-Side Variables:** Accessed via `process.env.NEXT_PUBLIC_KEY`. Next.js inlines these into the Javascript bundle during build time.
- **`.env` files:** Local files used to store these variables (`.env.local`, `.env.production`).

### 2. Attack Vector & Risk Analysis
- **Secret Leakage:** The most common risk is accidentally prefixing a sensitive secret (e.g., `NEXT_PUBLIC_STRIPE_SECRET_KEY`) with the public prefix. This makes the secret visible to anyone who views the site's source code or network tab.
- **Environment Inconsistency:** Using the wrong environment variables (e.g., production DB in dev) can lead to data corruption or accidental data exposure.
- **Git Exposure:** Committing `.env` files to version control (GitHub/GitLab) exposes all credentials to anyone with repo access.
- **Risk:** Compromised API keys can lead to financial loss, data breaches, or unauthorized access to third-party services.

### 3. Hardening & Remediation Guide

**Step 1: Strict Prefixing Rules**
- **NEVER** prefix database URLs, private API keys, or JWT secrets with `NEXT_PUBLIC_`.
- Only use `NEXT_PUBLIC_` for non-sensitive data like a public Analytics ID.

**Step 2: Environment Variable Validation**
Use a library like **Zod** or **t3-env** to validate that all required variables are present and secure before the app starts:
```typescript
import { createEnv } from "@t3-oss/env-nextjs";
import { z } from "zod";

export const env = createEnv({
  server: {
    DATABASE_URL: z.string().url(),
    STRIPE_SECRET: z.string().min(1),
  },
  client: {
    NEXT_PUBLIC_ANALYTICS_ID: z.string().min(1),
  },
  runtimeEnv: {
    DATABASE_URL: process.env.DATABASE_URL,
    STRIPE_SECRET: process.env.STRIPE_SECRET,
    NEXT_PUBLIC_ANALYTICS_ID: process.env.NEXT_PUBLIC_ANALYTICS_ID,
  },
});
```

**Step 3: Secure .gitignore**
Always ensure `.env`, `.env.local`, and `.env.production` are in your `.gitignore` file. Only commit `.env.example` with placeholder values.

**Step 4: Use Secret Managers**
In production (e.g., Vercel, AWS, Docker Secrets), use the platform's native secret management UI instead of `.env` files.

### 4. Relevant Configurations
**Correct `.gitignore` setup:**
```bash
# Environment variables
.env
.env.local
.env.production
.env.development.local
.env.test.local
.env.production.local
```

**Safe Usage in Code:**
```javascript
// server-side-file.js (Safe)
const db = process.env.DATABASE_URL; 

// client-side-file.js (Unsafe if sensitive)
const apiKey = process.env.NEXT_PUBLIC_MAPS_KEY;
```

