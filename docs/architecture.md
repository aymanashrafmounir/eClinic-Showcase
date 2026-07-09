# Architecture

## Overview

The production system uses a Vite React frontend and a serverless backend layer. Supabase handles Auth, Postgres, and row-level security. Cloudflare Pages hosts the frontend and functions. Backblaze B2 stores uploaded files through signed upload flows.

## Main Areas

- Frontend app: dashboard, patients, appointments, prescriptions, schedule, nutrition, settings
- Data platform: Supabase Postgres with SQL migrations and RLS policies
- Auth: Supabase-based user sessions and role-aware access
- Storage: Backblaze B2 object uploads
- Automation: protected appointment-summary endpoint and Cloudflare Worker cron
- Deployment scripts: project creation, secret sync, preview deploy, production deploy

## Key Decisions

- Supabase RLS reduces risk around patient and clinic records.
- Cloudflare Pages keeps hosting lightweight and repeatable.
- B2 stores clinical files outside the application repository.
- SQL migrations keep the medical workflow schema reviewable.
- Clone scripts support spinning up the same system for another doctor.

