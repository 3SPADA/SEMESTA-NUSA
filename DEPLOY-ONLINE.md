# SEMESTA NUSA — Deployment Runbook

## Target hosting

- Provider: Cloudflare Pages
- Account: R3DLAVA (the connected account with `r3dlavaofficial.workers.dev`)
- Existing Pages project: `semesta-nusa`
- Intended Pages hostname: `https://semesta-nusa.pages.dev`

## Current state (verified 17 December 2026)

The Pages project exists but is a blank project:
- zero deployments;
- no Git provider connected;
- no production build configuration;
- no active production deployment.

The URL currently returns HTTP 522 because there is no deployment. This is not the active production website.

## Important repository state

The GitHub repository `3SPADA/SEMESTA-NUSA` currently contains project documentation and `supabase/schema.sql`, but not the game HTML, runtime scripts, fonts, or image assets.

**Do not connect this repo to Pages as a production build until the complete game source and assets are committed.** Connecting it now would not deploy the game.

Candidate release package:
`Semesta-Nusa-Player-Accounts-Guest-Mode-v0.7.zip`

The package is a release candidate, not the active production build. Its contents include an `index.html`, `assets/`, and `supabase-config.js`.

## Deployment sequence

1. Add the complete, reviewed v0.7 package contents to the repository root (or use Cloudflare Direct Upload with the exact extracted package contents).
2. For a Git-connected static Pages build, use Framework preset **None**, no build command, and output directory `.` once `index.html` and `assets/` are at the repository root.
3. Deploy to the `semesta-nusa` Pages project in R3DLAVA.
4. Verify the live page loads, all assets resolve, and the browser console has no fatal errors.
5. Test all player entry paths: Guest Mode, new email/password registration, existing account login, guest upgrade, cloud save, and PeerJS room create/join.
6. Only after the tests pass, update Supabase Auth Site URL and allow-list to the final Pages hostname:
   - Site URL: `https://semesta-nusa.pages.dev`
   - Redirect allow-list: `https://semesta-nusa.pages.dev/**`
7. Create a new short link pointing to the Pages URL. The existing `https://is.gd/semestanusa` link currently redirects to the old Worker; do not assume it changes automatically.
8. Keep the old Worker live until the new site and new share link are verified. Retire it only after a deliberate cutover.

## Current live fallback

- Existing short link: https://is.gd/semestanusa
- Existing Worker: https://shiny-fog-0b89.belajarmedia24.workers.dev/

The old Worker belongs to the separate `belajarmedia24` Cloudflare account, not R3DLAVA. No changes have been made to it during this migration.

## Security

- Only the Supabase Publishable key may be present in frontend configuration.
- Never use Supabase Secret / `service_role` keys in browser code, GitHub, or static Pages assets.
- Keep Cloudflare and GitHub admin access protected with 2FA and recovery codes.
