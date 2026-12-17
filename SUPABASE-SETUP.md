# Supabase setup — SEMESTA NUSA v0.5

The Supabase project has already been created and configured:

- Organization: `Nusa Wave`
- Project: `semesta-nusa`
- Region: Singapore (`ap-southeast-1`)
- Database: PostgreSQL 17
- Table: `public.player_profiles`
- Row Level Security: enabled
- Project URL and browser Publishable key: included in `site/supabase-config.js` in the v0.5 package

The Cloud Save table stores a player's display name and save payload. RLS policies restrict each authenticated account to its own row. The save payload is limited to 200 KB.

## Remaining Auth configuration after Pages deployment

1. Open Supabase Dashboard → Authentication → URL Configuration.
2. Set the production Cloudflare Pages URL as the Site URL.
3. Add that same production URL to the allowed Redirect URLs. Add preview URLs only if they are needed for testing.
4. Review the email confirmation setting and keep email confirmation enabled for public signups.
5. Test sign-up, confirmation, sign-in, sign-out, and Cloud Save from separate browsers or devices.

The frontend uses only the Supabase Publishable key (`sb_publishable_...`). Never expose a Supabase Secret key or `service_role` key in browser code, GitHub, or the ZIP package.

## Security and beta caveats

RLS protects players' cloud profile rows from other authenticated users, but it does not make client-owned game state cheat-proof. Currency, purchases, competitive scores, and valuable rewards need trusted server-side validation before they are treated as authoritative.
