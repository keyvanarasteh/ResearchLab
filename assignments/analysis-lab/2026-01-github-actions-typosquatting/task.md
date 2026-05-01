# Analysis Lab Case Study: GITHUB ACTIONS TYPOSQUATTING
**UUID**: `549e50c6-4468-4045-9f0e-a63dd940bcb7`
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
**GitHub Actions Typosquatting** is a supply-chain attack where malicious actors publish GitHub Actions with names that are visually similar to popular, trusted actions. For example, an attacker might create `actions/check-out` to trick developers who intended to use the official `actions/checkout`.

When a developer uses a typosquatted action in their workflow YAML file, the malicious code executes within their CI/CD pipeline with the permissions granted to the `GITHUB_TOKEN` and access to any environment secrets.

### 2. Attack Vector & Risk Analysis
- **Credential Theft:** Malicious actions can exfiltrate secrets (AWS keys, Docker Hub credentials, NPM tokens) defined in the repository settings to an attacker-controlled server.
- **Source Code Tampering:** The action has access to the repository's source code. It can inject backdoors or malicious dependencies into the codebase during the build process.
- **Resource Hijacking:** Attackers can use the GitHub-hosted runners for cryptomining or launching DDoS attacks.
- **Persistence:** By modifying the workflow file or injecting a malicious script into the production build, the attacker can maintain long-term access.
- **Risk:** High. Since GitHub Actions are often trusted implicitly, developers may not audit the source code of every third-party action they use.

### 3. Hardening & Remediation Guide
To defend against typosquatting and supply chain attacks in GitHub Actions, follow these best practices:

**Step 1: Use Full Commit SHAs**
Instead of using mutable tags like `@v3`, use the immutable commit SHA. This ensures that even if the action's tag is moved to a malicious version, your workflow remains secure.
```yaml
# Vulnerable to tag-moving/typosquatting
uses: actions/checkout@v3

# Hardened (Immutable)
uses: actions/checkout@8e5e7e5ab8b370d6c329ec480221332ada57f0ab
```

**Step 2: Verify the Publisher**
Always check if the action is published by a **Verified Creator** (marked with a blue checkmark on the GitHub Marketplace).

**Step 3: Implement Principle of Least Privilege**
Explicitly define `permissions` in your workflow to limit what the `GITHUB_TOKEN` can do:
```yaml
permissions:
  contents: read
  packages: none
```

**Step 4: Use a Dependency Manager**
Tools like **Dependabot** or **Renovate** can help track and update your actions while alerting you to suspicious changes.

### 4. Relevant Configurations
**Vulnerable Workflow Example:**
```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actiions/checkout@v2 # Typo: 'actiions' instead of 'actions'
        with:
          fetch-depth: 0
```

**Secure/Hardened Workflow Example:**
```yaml
name: Secure CI
on: [push]

jobs:
  test:
    runs-on: ubuntu-latest
    permissions:
      contents: read # Restrict token to read-only access
    steps:
      - name: Checkout Code
        uses: actions/checkout@8e5e7e5ab8b370d6c329ec480221332ada57f0ab
      - name: Run Tests
        run: npm test
```

