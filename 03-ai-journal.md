## AI Journal Entry

**Prompt used:**
> Help me build/fix a bash script that probes several Medusa API endpoints and prints their HTTP status codes in a summary table.

**AI response summary:**
> The AI generated a script that loops through a list of endpoints, curls each one with timeouts, and records the status code, response time, and a human-readable note (OK, Not Found, Unauthorized, etc.) into a summary table.

**What was wrong / how I fixed it:**
> The original script didn't include the required `x-publishable-api-key` header, so every request to /store/products came back with a "not_allowed" error. I added the header manually using my publishable key and re-ran the script to confirm it returned real product data.




















