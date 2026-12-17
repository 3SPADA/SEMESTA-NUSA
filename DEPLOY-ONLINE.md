# Deploy SEMESTA NUSA Online — Free Beta

The current free-first route is **Cloudflare Pages + Supabase Free + the existing PeerJS room transport**. Render and Colyseus are not required for this beta.

1. Upload `Semesta-Nusa-Online-Free-v0.4.zip` to the root of this GitHub repository.
2. Create a Cloudflare Pages project connected to `3SPADA/SEMESTA-NUSA`.
3. Use Framework preset **None**, production branch `main`, output directory `dist`, and the build command from [CLOUDFLARE-PAGES-SETUP.md](CLOUDFLARE-PAGES-SETUP.md).
4. Configure Supabase using [SUPABASE-SETUP.md](SUPABASE-SETUP.md).
5. Test registration, email confirmation, sign-in, cloud save and PeerJS room join from separate browsers.

The v0.3 Colyseus server is retained as an optional future path under `online-core/server`; it still needs its own host and is not replaced by Supabase.

## Limits

This beta has not been load-tested and does not guarantee 100–500 concurrent players. Supabase handles accounts and player save data, not authoritative movement simulation. PeerJS rooms remain host/peer based.
