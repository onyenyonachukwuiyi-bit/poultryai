# Deployment

For local review, open `index.html` or run `python -m http.server 8080`. The included Compose file starts PostgreSQL, Redis, and a static Nginx web container. Before production, place the web app behind HTTPS, deploy FastAPI and the AI service separately, use managed PostgreSQL/Redis/object storage, inject secrets from a secret manager, add migrations and backups, and configure CI to run frontend, API, security, and AI contract tests.
