# StarryBio Wiki

StarryBio is a static, configurable link-in-bio site built with Astro. You edit one TypeScript configuration file, build static files, and deploy those files as a Cloudflare Worker with static assets.

It is a good fit for a personal profile, creator hub, or concise landing page that should be fast and inexpensive to operate. It is not a hosted multi-user service: each installation publishes one profile page, and there is no built-in sign-in, admin dashboard, database, or server-side content editor.

## Start here

1. New to StarryBio? Read [Getting Started](Getting-Started) to run the starter site and replace its placeholder content.
2. Ready to publish? Follow [Deploying to Cloudflare](Deploying-to-Cloudflare), then connect a name you own through [Domains and DNS](Domains-and-DNS).
3. Already operating an instance? Use [Operations and Updates](Operations-and-Updates) for safe changes, releases, rollback, and recovery guidance.

## Configure the site

- [Configuration Reference](Configuration-Reference) — every supported setting, required fields, and defaults.
- [Managing Content](Managing-Content) — profile, sections, links, featured cards, icons, and time-limited content.
- [Appearance and Branding](Appearance-and-Branding) — themes, layouts, motion, and footer branding.
- [Availability and Announcements](Availability-and-Announcements) — visitor-local schedules, status badges, and dismissible notices.
- [Assets and Generated Downloads](Assets-and-Generated-Downloads) — images, Simple Icons, Open Graph cards, QR codes, and vCards.
- [SEO and Analytics](SEO-and-Analytics) — metadata and supported analytics providers.

## Run and protect an instance

- [Deploying to Cloudflare](Deploying-to-Cloudflare) — build output, Worker configuration, verification, and no-binding deployment.
- [Domains and DNS](Domains-and-DNS) — `workers.dev`, custom domains, TLS, canonical URLs, and redirects.
- [Security and Privacy](Security-and-Privacy) — what is public, headers and CSP, analytics, and safe change practices.
- [Troubleshooting](Troubleshooting) — configuration, build, Cloudflare, domains, assets, and runtime symptoms.
- [FAQ and Limitations](FAQ-and-Limitations) — intentionally unsupported functionality and quick answers.

## Modify StarryBio

The following pages are for people changing the project itself rather than merely configuring a site:

- [Development Setup](Development-Setup)
- [Architecture and Customization](Architecture-and-Customization)
- [Testing and Contributing](Testing-and-Contributing)

## The operating model

```text
config/starrybio.config.ts + public/ assets
                 │
                 ├─ validation, generated assets, Simple Icons
                 ▼
             Astro build → dist/
                 │
                 ▼
      Wrangler static-assets deploy → Cloudflare Worker
                 │
                 ▼
       visitors receive a static profile page
```

StarryBio does not require Cloudflare D1, KV, R2, Durable Objects, Worker bindings, runtime environment variables, a server entry point, or a database. See [Deploying to Cloudflare](Deploying-to-Cloudflare) for the implications of that design.
