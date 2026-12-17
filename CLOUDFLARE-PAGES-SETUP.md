# Cloudflare Pages setup

Repository: `3SPADA/SEMESTA-NUSA`

Upload `Semesta-Nusa-Online-Free-v0.4.zip` to the repository root. Then create a Cloudflare Pages project connected to this GitHub repository.

- Framework preset: **None**
- Production branch: `main`
- Build command:

```sh
rm -rf .cf-pages dist && mkdir -p .cf-pages dist && unzip -q Semesta-Nusa-Online-Free-v0.4.zip -d .cf-pages && cp -R .cf-pages/site/. dist/
```

- Build output directory: `dist`

The ZIP must contain the `site/` folder at its root. The package from this project is already structured that way. See [SUPABASE-SETUP.md](SUPABASE-SETUP.md) to configure Auth and Cloud Save.
