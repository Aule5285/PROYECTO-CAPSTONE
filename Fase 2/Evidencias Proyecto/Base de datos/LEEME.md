# Base de datos — Xelera

Scripts SQL de Supabase (PostgreSQL + pgvector + RLS) tomados del repositorio del proyecto (carpeta `supabase/`).

- `schema.sql`: esquema base (organizations, profiles, agents, products, leads, lead_messages, etc.).
- Scripts `add_*.sql`, `pipeline_*.sql`, `tenant_saas_migration.sql`: evolución del esquema.
- `migrations/`: migraciones con fecha (appointments, memoria/RAG, analítica, billing, rule engine, lead scoring, QA).
