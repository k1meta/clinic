# 0002. Host on Azure Container Apps, keep Supabase Postgres

Status: accepted, 2026-12-01

## Context
There is no hosting today. The owner targets Azure roles and has Azure for Students credit. Budget: at most $30/month. The app needs a web process (Next.js) and a long-running worker (BullMQ). The database is Supabase Postgres, and the app also uses Supabase Auth.

## Decision
Run the web app and the worker as two Azure Container Apps in one environment, created by Terraform with Key Vault and Log Analytics. Keep Postgres and Auth on Supabase: a free `clinic-staging` project for staging, the existing project for prod. Keep Upstash Redis (free tier).

## Alternatives
- Azure Database for PostgreSQL Flexible Server: about $13+/month for the smallest tier per environment, and Supabase Auth would still be needed. Breaks the budget with two environments.
- AKS: over budget.
- Render or Fly: cheaper to start, but not Azure.

## Consequences
The database is outside Terraform. Its setup is documented and scripted (`db:push` plus voice migration), not created by IaC. Container Apps scale to zero for staging to save credit, which adds cold starts. Grafana Cloud (free) holds traces, logs and metrics; Log Analytics keeps only platform logs.
