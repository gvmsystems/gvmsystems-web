# GVM SYSTEMS SRL — site

HTML static (fără JavaScript, build cu Vite), găzduit pe Cloudflare Pages (proiect `gvmsystems`). Push pe `main` → deploy automat (GitHub Actions).

```bash
npm install
npm run dev      # http://localhost:5173
```

Redirect-urile `www.gvmsystems.com` și `gvmsystems.pages.dev` → `https://gvmsystems.com` (301) sunt Bulk Redirects la nivel de cont Cloudflare (lista `gvmsystems_canonical`), nu cod în proiect.

Secrete necesare în GitHub (Settings → Secrets and variables → Actions):
`CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID`.
