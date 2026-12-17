# Supabase operations — SEMESTA NUSA

## Project identity

- Organization: `Nusa Wave`
- Project: `semesta-nusa`
- Project ref: `bgzqbrwleukdgskigint`
- Region: Singapore (`ap-southeast-1`)
- Database: PostgreSQL 17
- Status: ACTIVE_HEALTHY (checked 17 December 2026)
- Project URL: `https://bgzqbrwleukdgskigint.supabase.co`

## Cloud Save

Table: `public.player_profiles`

- Primary key: `user_id` (references `auth.users.id`)
- Player display name: `display_name`
- Save payload: `save_data` (JSONB; maximum 200 KB)
- Modified timestamp: `updated_at`
- Row Level Security: enabled. Policies restrict a player to their own profile row.

## Target authentication model (v0.7 candidate)

- **Guest Mode:** Supabase anonymous sign-in, to let a new player enter without registering.
- **Permanent player account:** email + password using Supabase Auth.
- **Guest upgrade:** attach a verified email and password to the same guest identity so the existing `auth.uid()` and cloud profile row remain associated.
- Google OAuth is not required by this design.
- PeerJS remains the room transport; Colyseus experimental UI/adapter is excluded from v0.7.

## Required Auth configuration before releasing v0.7

1. Enable Anonymous Sign-Ins in Authentication → Providers / User Signups.
2. Review and enable Manual Identity Linking if required by the current project settings and the guest-upgrade flow.
3. Keep email provider enabled and email confirmation enabled for public account creation.
4. Configure the Site URL and allowed Redirect URLs only after the new Pages deployment is live and verified.
5. Test anonymous sign-in, guest upgrade, fresh signup, existing-account login, logout/login, and cloud save with different browsers.

### Auth URL configuration

Until the Pages deployment is live, keep the current live Worker URL as the active Site URL/redirect target if that is what the running version uses.

After the verified cutover:
- Site URL: `https://semesta-nusa.pages.dev`
- Allowed Redirect URL: `https://semesta-nusa.pages.dev/**`

The short link `https://is.gd/semestanusa` currently redirects to the old Worker and is not an OAuth callback. Create a new short link for the Pages URL after deployment.

## Security

The Supabase project currently reports a warning that leaked-password protection is disabled. Review Authentication → Password Security and enable it if it is available for the project's plan.

Only the Project URL and Publishable key belong in frontend code. Never expose Supabase Secret or `service_role` keys in HTML, JavaScript, ZIP packages, or GitHub.

RLS protects player profile rows but does not make client-owned game state authoritative. Currency, purchases, competitive scores, and valuable rewards need trusted server-side validation before release.
