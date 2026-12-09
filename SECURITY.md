# Security checklist

- Hash passwords with Argon2id; use short-lived access tokens and rotated refresh tokens.
- Enforce farm/case authorization in the service layer, not only in the UI.
- Validate MIME type, dimensions, extension and size before object storage; never trust filenames.
- Use private buckets and short-lived signed URLs for images.
- Add rate limiting, CORS allowlists, audit events, encrypted backups and secret management before deployment.
- Do not expose exact farm coordinates or private contact data in farmer or public responses.
