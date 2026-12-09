# Database plan

Use PostgreSQL with UUID primary keys and UTC timestamps. Core tables are `users`, `farms`, `farm_members`, `flocks`, `cases`, `case_images`, `symptoms`, `case_symptoms`, `diseases`, `disease_symptoms`, `treatment_protocols`, `vet_reviews`, `notifications`, and `audit_logs`. Add unique membership constraints, indexes on owner/farm/status, and foreign keys with restrictive deletes for audit and case history.
