# UniSphere — University Management System
Responsive university portal frontend with Supabase Auth and PostgreSQL backend.

## Modules
- Email/password sign-up and sign-in
- Admin, Teacher and Student roles
- Dashboard, students, courses, attendance, results and user list
- Add/edit/delete/search academic records
- PostgreSQL with Row Level Security

## Backend setup
1. Create a project at https://supabase.com.
2. Run all SQL from `supabase/schema.sql` in Supabase SQL Editor.
3. Copy Project URL and anon/publishable key from Project Settings → API.
4. Put those values in `config.js`. Never use the service_role key in browser code.
5. In Authentication → URL Configuration add your deployed website URL.

## First admin
Register your own account, then run in SQL Editor:
`update public.profiles set role='admin' where id=(select id from auth.users where email='YOUR_EMAIL');`
New signups are Students by default.

## Public deployment
Import this GitHub repository into Vercel (Framework: Other, build command blank, output directory root). Deploy. GitHub Pages can host static frontend files but does not run the backend; Supabase provides hosted authentication/database.

## Security notice
This is a student project starter. Attendance/results are currently visible to all authenticated users; add student-specific row policies before using real student records. Configure production email/SMTP, audit logs, backups and privacy controls before real-world use.
