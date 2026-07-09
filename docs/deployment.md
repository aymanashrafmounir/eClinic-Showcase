# Deployment

The production project targets Cloudflare Pages with Supabase and Backblaze B2.

## Required Services

- Supabase project
- Cloudflare Pages project
- Backblaze B2 bucket
- Resend account for appointment summary email
- Cloudflare Worker cron for scheduled summaries

## Example Environment

```env
VITE_SUPABASE_URL=
VITE_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
DATABASE_URL=
CLOUDFLARE_API_TOKEN=
CLOUDFLARE_ACCOUNT_ID=
CLOUDFLARE_PAGES_PROJECT=
PUBLIC_APP_URL=
APPOINTMENT_SUMMARY_CRON_SECRET=
RESEND_API_KEY=
RESEND_FROM_EMAIL=
B2_KEY_ID=
B2_APPLICATION_KEY=
B2_BUCKET_NAME=
B2_REGION=
B2_ENDPOINT=
B2_OBJECT_PREFIX=eclinic
ADMIN_EMAIL=admin@eclinic.local
ADMIN_PASSWORD=
```

This file is illustrative only. No production values are included.

