# Features

- Clinic dashboard
- Patient records
- Appointment scheduling
- Daily schedule view
- Prescription creation and detail pages
- Supporting file uploads
- Medication catalog
- Nutrition planning workspace
- Settings for clinic identity and summary emails
- Protected cron endpoint for tomorrow appointment summaries
- Supabase SQL migrations and RLS verification
- Multi-clinic cloning workflow

## Implementation Highlights

- RLS policies are separated into SQL migration files
- Admin seed and database recreate scripts support repeatable setup
- Protected cron endpoint uses a shared secret
- Public and service-role Supabase access are separated
- Upload storage is abstracted behind B2 helpers

