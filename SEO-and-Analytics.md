# SEO and Analytics

StarryBio creates ordinary page metadata at build time and can load one supported third-party analytics script. Since the site is static, metadata and analytics settings are public configuration; none of these features provide a private server-side event pipeline.

## Metadata and sharing cards

```ts
seo: {
  title: 'Morgan Lee — Design and writing',
  description: 'Projects, notes, and ways to get in touch.',
  image: '/og.png',
  canonicalUrl: 'https://links.example.com',
  themeColor: '#6ee7b7',
},
```

| Field          | When to set it                                        | Fallback                  |
| -------------- | ----------------------------------------------------- | ------------------------- |
| `title`        | Use a concise public site title.                      | `pageTitle`               |
| `description`  | Describe the page for search/share previews.          | `profile.description`     |
| `image`        | Use a public image for Open Graph and Twitter cards.  | No image metadata         |
| `canonicalUrl` | Set the final HTTPS URL after connecting your domain. | No canonical URL metadata |
| `themeColor`   | Set browser UI color when relevant.                   | Current theme accent      |

The page emits a title, description, `theme-color`, Open Graph website/title/description values, and Twitter card/title/description values. When `canonicalUrl` exists, it emits canonical and Open Graph URL metadata. When `image` exists, it emits Open Graph image metadata and selects the `summary_large_image` Twitter card; otherwise it uses `summary`.

An `seo.image` that is already HTTP(S) is used as-is. A root-relative or local path becomes an absolute URL only when `canonicalUrl` is configured. Set both before asking social platforms to refresh previews. [Assets and Generated Downloads](Assets-and-Generated-Downloads) describes the optional matching `ogImage` generator.

## Analytics overview

The default is:

```ts
analytics: { provider: 'none' },
```

Supported providers are `cloudflare`, `google`, `plausible`, `umami`, and `custom`. StarryBio emits an external script element and provider data attributes; it deliberately emits no inline analytics initialization script. Google Analytics receives a small bundled runtime initialization because GA4 requires it.

Configure one provider at a time. All tokens, IDs, URLs, and custom data attributes in this configuration are present in the built HTML and should be treated as public identifiers, not secrets.

## Cloudflare Web Analytics

```ts
analytics: {
  provider: 'cloudflare',
  token: 'your-site-token',
},
```

`token` is required and must contain only letters, numbers, underscores, or hyphens. The generated script source is Cloudflare’s `static.cloudflareinsights.com` beacon and receives the token through `data-cf-beacon`.

Obtain the token from the Cloudflare Web Analytics setup for the exact public site. Do not confuse this public client token with Cloudflare API credentials.

## Google Analytics 4

```ts
analytics: {
  provider: 'google',
  measurementId: 'G-XXXXXXXXXX',
  sendPageView: true, // optional; defaults to true
  config: {
    // Optional GA4 configuration values: strings, numbers, or booleans only
  },
},
```

`measurementId` must be a GA4-style `G-…` ID. `scriptSrc` is optional and, when supplied, must be an HTTPS URL. Without it, StarryBio uses Google Tag Manager’s standard `gtag/js?id=<measurement ID>` script URL.

The included runtime creates `dataLayer`/`gtag`, sends the GA initialization call once, and honors `sendPageView` (default `true`). Because the stock site uses Astro’s client router, subsequent page-load events can send a page-view event when enabled. The project does not add custom event tracking for link clicks.

## Plausible

For a current Plausible installation, use the exact per-site script URL Plausible provides:

```ts
analytics: {
  provider: 'plausible',
  scriptSrc: 'https://plausible.io/js/pa-XXXXXXXX.js',
},
```

The legacy form remains supported for existing installations:

```ts
analytics: {
  provider: 'plausible',
  domain: 'links.example.com',
},
```

At least one of `scriptSrc` or `domain` is required. `scriptSrc` must use HTTPS. Prefer the provider’s current per-site URL for new deployments.

## Umami

```ts
analytics: {
  provider: 'umami',
  websiteId: 'your-website-id',
  scriptSrc: 'https://cloud.umami.is/script.js',
},
```

Both fields are required. `websiteId` accepts letters, numbers, underscores, and hyphens; `scriptSrc` must be HTTPS. For a self-hosted Umami instance, use its HTTPS script URL and update the CSP as described below.

## Custom analytics script

```ts
analytics: {
  provider: 'custom',
  scriptSrc: 'https://analytics.example.com/script.js',
  dataAttributes: {
    site: 'links-example',
    mode: 'production',
  },
},
```

`scriptSrc` is required and must be HTTPS. `dataAttributes` values must be strings; their names must be lowercase, start with a letter, and otherwise contain only letters, digits, or hyphens. StarryBio prefixes them with `data-`.

You cannot use `starrybio-provider`, `measurement-id`, `send-page-view`, or `config` as custom attribute names because they are reserved by StarryBio’s analytics integration.

## Content Security Policy changes

`public/_headers` has a restrictive CSP that already allows the documented Google, Cloudflare, Plausible, and Umami hosts. It does **not** automatically allow every HTTPS analytics host simply because validation accepts it.

Before deploying a self-hosted or custom script, add the script host to `script-src` and the provider’s event-collection host to `connect-src` in `public/_headers`. Keep the allowlist as narrow as possible. For example, if a provider loads from and sends events to `https://analytics.example.com`, review both directives:

```text
script-src 'self' https://analytics.example.com ...
connect-src 'self' https://analytics.example.com ...
```

Do not add `script-src 'unsafe-inline'`; StarryBio’s built-in setup avoids inline analytics initialization. Build, preview, and inspect the browser console after changing headers. A CSP block often appears there as a clear policy violation.

## Privacy and verification

1. Read the analytics provider’s terms and privacy documentation before enabling it; StarryBio does not manage visitor consent or data retention for third parties.
2. Publish an appropriate privacy notice if your jurisdiction or provider requires it.
3. Use `pnpm preview` to make sure the script is not blocked by the CSP.
4. After production deployment, verify metadata with the final canonical domain and give social platforms time to refresh cached previews.
5. Never place Cloudflare API tokens, passwords, private keys, or other secrets in `analytics` or any site configuration field.

Continue with [Security and Privacy](Security-and-Privacy) for the broader public-data and header model.
