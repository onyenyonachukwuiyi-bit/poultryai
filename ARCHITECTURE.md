# PoultryAI architecture

The product is split into a farmer-facing client, a FastAPI domain API, a separately deployable AI service, and controlled data services.

```text
Web / Flutter offline client
          ↓ JWT + signed upload URL
FastAPI /api/v1  ↔ PostgreSQL + Redis/Celery
          ↓              ↓
  AI inference service   S3-compatible object storage
          ↓
validated prediction + safety engine + veterinarian review
```

The AI output is advisory. `TreatmentSafetyService` must only return active, approved knowledge-base protocols. A missing or stale protocol must produce a referral, never generated treatment text. Case images should be validated, virus-scanned, stored under generated keys, and served through short-lived signed URLs.
