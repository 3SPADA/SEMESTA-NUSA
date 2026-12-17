# Cloudflare Pages setup

Repository: `3SPADA/SEMESTA-NUSA`

Upload `Semesta-Nusa-Online-Free-v0.5-Indonesia.zip` to the repository root, then create a Cloudflare Pages project connected to this GitHub repository.

Use these settings:

- Framework preset: **None**
- Production branch: `main`
- Build command:

```sh
rm -rf .cf-pages dist && mkdir -p .cf-pages dist && unzip -q Semesta-Nusa-Online-Free-v0.5-Indonesia.zip -d .cf-pages && cp -R .cf-pages/site/. dist/
```

- Build output directory: `dist`

The ZIP contains the `site/` folder at its root. The v0.5 package already has its Supabase browser configuration; do not replace it with a Secret or `service_role` key.

After the first successful deployment, copy the production Pages URL into Supabase Dashboard → Authentication → URL Configuration. Set it as the Site URL and add it to the allowed Redirect URLs. Then test sign-up, email confirmation, sign-in, and cloud save.

See [SUPABASE-SETUP.md](SUPABASE-SETUP.md) for the existing project details and final auth configuration.
