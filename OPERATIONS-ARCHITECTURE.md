# SEMESTA NUSA — Account Ownership & Operations

Last audited: 17 December 2026

## Ownership map

| System | Official home | Purpose |
|---|---|---|
| Hosting | Cloudflare R3DLAVA account | Static web hosting via Pages |
| Code | GitHub `3SPADA/SEMESTA-NUSA` | Versioned source and deployment history |
| Player identity | Supabase `semesta-nusa` in Nusa Wave | Guest and email/password authentication |
| Player saves | Supabase `public.player_profiles` | Per-player cloud progress |
| Room transport | PeerJS | Early room-based multiplayer |
| Share URL | Short-link service | Public entry point; update only after cutover |

## Cloudflare

The selected official hosting account is the connected R3DLAVA account, whose workers.dev account subdomain is `r3dlavaofficial.workers.dev`.

Its Pages project `semesta-nusa` exists but has not been deployed. It has no Git provider connected and no build settings.

The currently live Worker `shiny-fog-0b89.belajarmedia24.workers.dev` is in a different Cloudflare account. It is the fallback and must not be deleted or changed until the R3DLAVA replacement is fully verified.

## GitHub

Repository: https://github.com/3SPADA/SEMESTA-NUSA

The repository currently contains documentation and the Supabase schema only. It is not yet a complete source repository and must not trigger a Pages deployment until the application HTML and all assets are added.

## Supabase

Project `semesta-nusa` is ACTIVE_HEALTHY. Cloud Save table `public.player_profiles` exists with RLS enabled. The v0.7 guest authentication configuration still needs to be enabled and tested before it is a production login path.

## Account security policy

- Keep one designated owner account for each production service.
- Enable 2FA and store recovery codes in a secure password manager.
- Do not share passwords, access tokens, OAuth client secrets, or Supabase service-role keys in chat or source files.
- Give collaborators the minimum role required.
- Keep a written record of active production URLs, project references, and deployment dates.
- Retain the previous deployment as rollback until the new deployment and save/login flows pass tests.

## Cutover checklist

- [ ] Confirm Supabase admin access and enable Anonymous Sign-Ins.
- [ ] Add complete v0.7 source and assets to GitHub or perform verified Direct Upload.
- [ ] Deploy Cloudflare Pages in R3DLAVA.
- [ ] Verify game boot, assets, guest mode, email/password, guest upgrade, Cloud Save, and PeerJS rooms.
- [ ] Update Supabase Auth Site URL and redirect allow-list.
- [ ] Create a new public short link to the verified Pages deployment.
- [ ] Retain the old Worker until the new route has been tested by players.
