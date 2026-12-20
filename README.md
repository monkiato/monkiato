# monkiato website

Static site for [monkiato.com](https://monkiato.com), built with [Astro](https://astro.build/) and published with GitHub Pages.

## Run locally

```bash
npm install
npm run dev      # http://localhost:4321
npm run build    # static output in dist/
```

## Deploy

Every push to `main` runs `.github/workflows/pages.yml`, which builds the site and publishes `dist/` to GitHub Pages.

One-time setup:

1. Repo **Settings → Pages → Source: GitHub Actions**.
2. **Settings → Pages → Custom domain: `monkiato.com`**, then enable **Enforce HTTPS** once the certificate is issued.
3. At the domain provider, point the apex `monkiato.com` to GitHub Pages (four `A` records: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`) and make `www` a `CNAME` to `monkiato.github.io`.
   Only the apex and `www` change: subdomains such as `letalis.monkiato.com` keep pointing at the server.

## Structure

- `src/pages/` – `index` (Letalis-first home), `letalis`, `about`
- `src/layouts/BaseLayout.astro` – head/meta, nav, footer, light/dark toggle
- `src/styles/global.css` – all styles. Brand blue for the site, Letalis' own green palette for the game sections
- `public/images/` – logos and Letalis art. The monkiato logos must not be modified
