# AI service contract

Implement replaceable interfaces for `ImageQualityService`, `ImageClassifier`, `SymptomEncoder`, `FlockEncoder`, `MultimodalFusionModel`, and `TreatmentSafetyService`.

The current UI is a development mock. There are no validated production metrics and no real model weights in this deliverable. Every production prediction should carry model version, calibration version, confidence band, explanation factors, and escalation reasons. Data splits must happen by farm/flock/bird to avoid leakage; only veterinarian- or lab-confirmed cases should enter the training set.
