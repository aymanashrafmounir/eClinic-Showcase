# Security

## Public Showcase Policy

This repository contains documentation only. It does not publish patient data, source code, SQL dumps from production, uploaded files, Supabase keys, B2 keys, Resend keys, or Cloudflare tokens.

## Production Controls

- Supabase RLS protects patient and clinic records
- Service-role access is server-side only
- Public client uses anon key only
- B2 upload access is signed and scoped
- Cron endpoint requires a shared secret
- Admin seed credentials are environment-driven
- Verification SQL checks RLS state

## Required Key Rotation

The private original repository had Supabase credentials committed in `.env.local`. Rotate those Supabase keys before exposing anything derived from that repository.

