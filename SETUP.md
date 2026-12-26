# Setup and deployment
1. Create a free Supabase project: https://supabase.com/dashboard
2. Run `supabase/schema.sql` in SQL Editor.
3. Copy Project URL and anon/publishable key from Project Settings → API into `config.js`.
4. Register an account on the site. Promote your own account to Admin using the SQL statement at the end of schema.sql.
5. Import repository `alizulqarnain4242-lab/ali-zulqarnain` into https://vercel.com/new. Choose Framework Preset **Other**, leave build command blank, output directory `./`, then deploy.
6. Add the Vercel URL in Supabase Authentication → URL Configuration.

Never publish the Supabase service_role key, database password or any private credential. GitHub is the source-code host; Vercel serves the website and Supabase runs the backend/database. GitHub Pages alone cannot run a backend.

This is a student project starter, not a fully audited SIS. Before real student use, implement row-level student data access, audit logging, validation, backups and production email delivery.
