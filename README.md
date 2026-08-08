
# Operation Secure Core — Week 2 Security Dossier

## What I Built
I deployed a Medusa e-commerce backend locally (Postgres + Redis via Docker), confirmed it was running by hitting the `/store/products` endpoint with a publishable API key, and built a bash script (`api_probe.sh`) that probes six API endpoints and reports their HTTP status codes in a summary table. I also documented my AI-assisted debugging process and reflected on how secrets like `DATABASE_URL` should be handled.

## What Surprised Me
I didn't expect so many endpoints to respond differently by design — `/store/products` returned data freely (200), but `/store/carts` and `/store/customers` came back as 404 since they need an active session/resource ID, while `/admin/products` and `/store/orders` returned 401 Unauthorized. It made it clear how much of an API's "attack surface" isn't about broken security — it's about understanding which doors are supposed to be locked, and why.
