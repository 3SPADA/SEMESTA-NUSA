# SEMESTA NUSA ONLINE — Free Beta v0.5

HTML5 social metaverse game. The current free-first deployment uses:

- **Cloudflare Pages** for static game hosting.
- **Supabase Free** for email authentication and cloud player saves.
- **Existing PeerJS room transport** for early room-based multiplayer.

## Current backend

The Supabase project `semesta-nusa` has been created in the Nusa Wave organization in Singapore (`ap-southeast-1`). The `public.player_profiles` Cloud Save table is deployed with Row Level Security enabled. The v0.5 package already contains the browser-safe Project URL and Publishable key in `site/supabase-config.js`.

Never place a Supabase Secret or `service_role` key in browser code or this repository.

## Deploy the website

1. Upload `Semesta-Nusa-Online-Free-v0.5-Indonesia.zip` to the repository root.
2. Connect this GitHub repository to a Cloudflare Pages project.
3. Follow [Cloudflare Pages setup](CLOUDFLARE-PAGES-SETUP.md).
4. Add the final Pages URL to Supabase Authentication → URL Configuration and allowed Redirect URLs.
5. Test registration, email confirmation, sign-in, Cloud Save, and PeerJS room join from separate browsers.

The optional Colyseus server from v0.3 is retained in the package as a future server-authoritative path. It is not required for the Free Beta.

**Important:** this is an early beta, not a tested 100–500 concurrent-player production deployment. Cloud Save is not an anti-cheat system; competitive rewards and purchases need trusted server-side validation.
