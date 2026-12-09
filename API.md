# API

The scaffold exposes:

- `GET /api/v1/health`
- `POST /api/v1/cases`
- `GET /api/v1/cases/{case_id}`

Responses use the requested `{success, data}` envelope. The case endpoint is intentionally a contract scaffold; authentication, authorization, PostgreSQL persistence, image uploads, and veterinarian endpoints are the next production work items.
