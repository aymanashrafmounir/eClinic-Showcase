# eClinic Showcase

Public portfolio case study for a multi-feature clinic operations platform.

This repository is a sanitized showcase. The private production source, patient data, credentials, file uploads, and database exports are intentionally not included.

## What This Project Shows

- Clinic dashboard for patients, appointments, prescriptions, and schedules
- Supabase-backed data model with Auth, Postgres, and RLS
- Cloudflare Pages frontend with serverless functions
- Backblaze B2 signed upload flow
- Medication catalog and nutrition planning modules
- Appointment summary email automation through a protected cron endpoint
- Multi-clinic configuration pattern for cloning the system to new doctors
- Arabic and English UX considerations

## Tech Stack

- React 18
- Vite
- TypeScript
- Supabase Auth and Postgres
- Supabase RLS
- Cloudflare Pages
- Cloudflare Pages Functions
- Backblaze B2
- Resend
- Vitest

## Recruiter Notes

This project demonstrates healthcare workflow engineering: secure data access, role-aware clinic operations, appointment scheduling, prescription generation, file upload safety, automation, and data migration planning.

## Documentation

- [Architecture](docs/architecture.md)
- [Features](docs/features.md)
- [Deployment](docs/deployment.md)
- [Security](docs/security.md)

## Critical Security Note

The private source repository previously contained local Supabase credentials in a tracked `.env.local` file. Those credentials must be rotated in Supabase before any public exposure of the original repository. This showcase does not include those values.

