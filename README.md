# PoultryAI MVP

This is a polished, interactive product prototype for PoultryAI’s farmer experience. It demonstrates the core journey: overview → check a bird → symptoms → safety-conscious development AI assessment → veterinarian request.

## Run it

Open `index.html` in a browser, or serve this folder with any static server:

```bash
python -m http.server 8080
```

Then visit `http://localhost:8080`.

## Safety and production boundary

The assessment shown is clearly labelled **Development AI — not clinically validated**. It intentionally does not provide medicines, dosages, withdrawal periods, or fabricated model metrics. In a production build, the UI should call a FastAPI backend and display only active, veterinarian-approved treatment protocols from the controlled knowledge base.

The prototype currently uses local in-memory state so the interaction can be reviewed without credentials or external services. It does not claim to persist cases, upload images, authenticate users, or provide a real clinical diagnosis.

## Recommended next implementation

Create the FastAPI modules from the attached brief (`auth`, `farms`, `flocks`, `cases`, `diagnosis`, `treatments`, `veterinarians`, `audit`) with PostgreSQL + SQLAlchemy, then replace the local `openCase()` flow with API calls. Keep `DiseasePredictionService`, `ImageQualityService`, and `TreatmentSafetyService` behind interfaces so a validated model and approved protocols can be introduced independently.
