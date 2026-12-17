# Supabase Free setup

The v0.4 package includes the SQL schema at `supabase/schema.sql` and browser config at `site/supabase-config.js`.

1. Create a Supabase Free project.
2. Run `supabase/schema.sql` in SQL Editor.
3. Copy the Project URL and Publishable key (`sb_publishable_...`) from Project Settings → API Keys.
4. Put those values into `site/supabase-config.js` inside the ZIP package, then rebuild/upload the ZIP.
5. Set Supabase Authentication → URL Configuration to the public Cloudflare Pages game URL, and add that URL to allowed Redirect URLs.
6. Enable email confirmation for public signups; test confirmation and password login.

The browser uses only the Publishable key with Row Level Security. Never expose a Secret or `service_role` key.
