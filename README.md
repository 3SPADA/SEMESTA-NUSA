# SEMESTA NUSA ONLINE — Free Beta

HTML5 social metaverse game. The current free-first deployment uses:

- **Cloudflare Pages** for static game hosting.
- **Supabase Free** for email authentication and cloud player saves.
- **Existing PeerJS room transport** for early room-based multiplayer.

## First setup

1. Upload `Semesta-Nusa-Online-Free-v0.4.zip` to this repository's root.
2. Follow [Cloudflare Pages setup](CLOUDFLARE-PAGES-SETUP.md).
3. Follow [Supabase setup](SUPABASE-SETUP.md) and configure `site/supabase-config.js` in the package before the public build.

The optional Colyseus server from v0.3 is retained in the package as a future server-authoritative path. It is not required for the Free Beta.

**Important:** this is an early beta, not a tested 100–500 concurrent-player production deployment. Cloud Save is not an anti-cheat system; competitive rewards and purchases need trusted server-side validation.
