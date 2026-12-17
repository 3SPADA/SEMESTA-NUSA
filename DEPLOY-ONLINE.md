# Deploy SEMESTA NUSA Online — Free Beta v0.5

The free-first route is **Cloudflare Pages + Supabase Free + existing PeerJS room transport**. Render and Colyseus are not required for this beta.

1. Upload `Semesta-Nusa-Online-Free-v0.5-Indonesia.zip` to the root of this GitHub repository.
2. Create a Cloudflare Pages project connected to `3SPADA/SEMESTA-NUSA`.
3. Use Framework preset **None**, production branch `main`, output directory `dist`, and the build command from [CLOUDFLARE-PAGES-SETUP.md](CLOUDFLARE-PAGES-SETUP.md).
4. Set the production Pages URL in Supabase Authentication → URL Configuration and add it to allowed Redirect URLs.
5. Test registration, email confirmation, sign-in, cloud save, and PeerJS room join from separate browsers.

The Supabase project `semesta-nusa` already exists in Singapore. Its `public.player_profiles` table is deployed with RLS enabled. The v0.5 package includes the public Project URL and Publishable key in its browser config. Do not use a Secret or `service_role` key in the frontend.

The optional Colyseus server remains under `online-core/server`; it still needs its own host and is not used by the Free Beta.

## Limits

This beta has not been load-tested and does not guarantee 100–500 concurrent players. Supabase handles accounts and player save data, not authoritative movement simulation. PeerJS rooms remain host/peer based.
