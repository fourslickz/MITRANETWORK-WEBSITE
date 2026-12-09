# Mitranetwork website

Nuxt 3 SSR website starter for Mitranetwork — IT Infrastructure, Cloud, DevOps & Managed Services.

## Run locally

Use Node.js 20.12 or newer.

```bash
npm install
npm run dev
```

Open http://localhost:3000.

The site supports Bahasa Indonesia (default) and English. Use the ID / EN control in the top bar to switch languages; the selection is saved in a cookie.

## Production build

```bash
npm run build
node .output/server/index.mjs
```

## Before launch

1. Confirm the legal business name and brand/trademark availability.
2. Confirm the production domain. The starter currently uses `https://mitranetwork.id`; update it in `nuxt.config.ts`, page canonical URLs, `public/robots.txt`, and `public/sitemap.xml` if different.
3. Replace `hello@mitranetwork.id` with a monitored business email if needed.
4. Add real case studies and only publish metrics/results that can be substantiated.
5. Add a privacy policy and cookie notice if analytics, tracking, or lead capture is enabled.
6. Configure Google Search Console and submit `/sitemap.xml`.
7. Add real social profile URLs and an OG image before launch.

## SEO included

- Server-side rendering with Nuxt.
- Per-page title and meta description.
- Canonical URLs.
- Open Graph metadata on the homepage.
- `robots.txt` and XML sitemap.
- Semantic headings and crawlable internal links.
- Responsive layout and lightweight CSS.

## Notes

The contact form currently prepares an email via `mailto:`. It does not store or transmit form submissions to a backend. Connect a secure form endpoint/CRM before using it for production lead capture.
