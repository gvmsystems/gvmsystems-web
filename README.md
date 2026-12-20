# GVM SYSTEMS SRL — site

HTML static (fără JavaScript, build cu Vite), găzduit pe Cloudflare Pages (proiect `gvmsystems`). Push pe `main` → deploy automat (GitHub Actions).

```bash
npm install
npm run dev      # http://localhost:5173 (doar Vite, fără functions/)

# Ca în producție, cu functions/_middleware.js (redirect www/pages.dev → gvmsystems.com):
npm run build && npx wrangler pages dev dist   # http://localhost:8788
```

Secrete necesare în GitHub (Settings → Secrets and variables → Actions):
`CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID`.
