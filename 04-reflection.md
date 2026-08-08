# Security Reflection

**1. Why is DATABASE_URL kept in .env instead of hardcoded in application code?**
Hardcoding credentials directly in source code means they get committed to Git and pushed to GitHub, where anyone with repo access (or a public repo, anyone at all) can read them. Keeping DATABASE_URL in a .env file that's gitignored means the actual database password never leaves the local machine or server, and different environments (dev, staging, prod) can each use their own values without changing code.

**2. What happens if someone pushes .env to a public GitHub repo?**
The real database credentials become publicly visible immediately, and bots actively scan GitHub for exposed .env files and secrets within minutes of a push. An attacker could use the leaked DATABASE_URL to connect directly to the production database, read or delete customer data, or pivot further into the infrastructure.

**3. What would you do in the first 30 minutes if you discovered a leaked secret?**
First, rotate the credential immediately — change the database password so the leaked one stops working, since removing it from Git history alone doesn't undo the exposure. Then remove the .env from the repo, add it to .gitignore, and scrub it from Git history (e.g. with git filter-repo or BFG). Finally, check logs/audit trails for any unauthorized access during the exposure window and report the incident if company policy requires it.
