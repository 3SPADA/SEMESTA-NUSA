# SEMESTA NUSA — Online Social Metaverse

Status: migration to the R3DLAVA Cloudflare account is in progress.

## Official system map

- **Hosting target:** Cloudflare Pages project `semesta-nusa` in the R3DLAVA Cloudflare account.
- **Source repository:** https://github.com/3SPADA/SEMESTA-NUSA
- **Player accounts and cloud saves:** Supabase project `semesta-nusa`, organization `Nusa Wave`, Singapore region (`ap-southeast-1`).
- **Room multiplayer:** existing PeerJS room transport.
- **Experimental Colyseus:** excluded from the v0.7 candidate.
- **Google OAuth:** not part of the intended player login. The target flow is Guest Mode plus Semesta Nusa email/password accounts.

## Production and migration status

The currently working production site remains:

- Short link: https://is.gd/semestanusa
- Current destination: https://shiny-fog-0b89.belajarmedia24.workers.dev/

That Worker belongs to the separate `belajarmedia24` Cloudflare account. It must remain available until the replacement has been deployed and tested.

The replacement Pages project is named `semesta-nusa` and is in the R3DLAVA account (`r3dlavaofficial.workers.dev`). It currently has **zero deployments** and returns no live site yet. Do not point players to it until it passes the release checklist.

## Repository contents warning

This GitHub repository currently contains documentation and the Supabase schema only. The application package (HTML, assets, fonts, and browser config) has not yet been committed here. Therefore, **do not connect this repository to Cloudflare Pages for production builds yet**; it would not deploy the game.

The v0.7 release candidate is packaged separately as `Semesta-Nusa-Player-Accounts-Guest-Mode-v0.7.zip`. It includes the game page, assets, Supabase browser config, Guest Mode, email/password accounts, and PeerJS room flow. It is a candidate build, not the active live deployment.

## Supabase project

- Project ref: `bgzqbrwleukdgskigint`
- Project URL: `https://bgzqbrwleukdgskigint.supabase.co`
- Database: PostgreSQL 17
- Cloud Save table: `public.player_profiles`
- RLS: enabled; a player can access their own profile row.
- The browser Publishable key is included in the release package. Never commit a Secret key or `service_role` key.

## Release rule

1. Keep the current Worker running while preparing the R3DLAVA Pages deployment.
2. Commit the complete release files and assets to this repository (or use an explicitly tested direct upload).
3. Deploy Pages and test Guest Mode, account signup/login, cloud save, and PeerJS rooms.
4. Set the final Pages URL in Supabase Auth URL Configuration only after confirming the deployed URL.
5. Create a new share link for the new production URL; the existing short link currently points to the old Worker.
6. Retire the old Worker only after the new site is verified and the public link has been switched.

Never put provider secrets or service-role credentials in frontend files or repository history.
