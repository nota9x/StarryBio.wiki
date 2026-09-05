StarryBio is a static Astro project. Every supported provider uses the same application build:

```text
StarryBio source/config → pnpm build → portable dist/ → hosting-provider layer
```

`pnpm build` requires no hosting account or provider credentials. It validates `config/starrybio.config.ts`, generates configured assets and icons, and creates a complete static site in `dist/`. Provider selection happens only after that build.

## Supported providers

| Provider           | Provider file     | Build command | Publish directory | Deployment guide                         |
| ------------------ | ----------------- | ------------- | ----------------- | ---------------------------------------- |
| Cloudflare Workers | `wrangler.jsonc`  | `pnpm build`  | `dist`            | [Cloudflare](Deploying-to-Cloudflare)    |
| Vercel             | `vercel.json`     | `pnpm build`  | `dist`            | [Vercel](Deploying-to-Vercel)            |
| Netlify            | `netlify.toml`    | `pnpm build`  | `dist`            | [Netlify](Deploying-to-Netlify)          |
| Other static hosts | provider-specific | `pnpm build`  | `dist`            | Use the portability notes below.         |

No supported provider needs an Astro adapter because StarryBio has no on-demand/server-rendered routes. Do not install `@astrojs/vercel`, `@astrojs/netlify`, or another server adapter unless a future source change genuinely adds server-side behavior.

## Shared behavior

- `src/pages/404.astro` builds to `dist/404.html`. Cloudflare selects it through `assets.not_found_handling`; Vercel and Netlify detect it natively.
- `public/_headers` is the canonical security/cache policy and is consumed directly by Cloudflare Workers and Netlify.
- Vercel does not consume `_headers`, so `vercel.json` contains a small equivalent header translation. A unit test keeps its security headers aligned with `_headers`.
- Hashed `/_astro/*` files are cached for one year as immutable. Authored `/assets/*` files use a one-day revalidating browser cache. HTML is revalidated.
- `.node-version` pins Node.js 24 for reproducible local/Netlify builds. Vercel maps the compatible `package.json` engine range to its supported Node.js 24 runtime. `packageManager` pins pnpm 11.25.0.

The stock project has no required or optional application environment variables. It has no runtime variables, secrets, functions, bindings, databases, or storage services. Provider authentication variables used by a deployment system are operational credentials, not StarryBio application configuration.

## Add another static host

Build with `pnpm build` and publish the resulting `dist/` directory at the hostname root. Configure the host to:

1. return `404.html` with HTTP status 404 for unknown paths;
2. apply the security and cache intent from `public/_headers` using its native syntax;
3. use Node.js 24 and pnpm 11.25.0 for remote builds; and
4. rebuild whenever `config/starrybio.config.ts`, source code, or public assets change.

This works for a plain static server, object storage/CDN, or a future Docker/self-hosted target without adding provider checks to application components. A platform such as Railway, Render, or Fly.io may need a thin static web-server/container layer, but it should still serve the unchanged `dist/` artifact.

## Local verification

```bash
pnpm install
pnpm build
pnpm preview
```

`pnpm preview` uses Astro and is provider-neutral. Use `pnpm preview:cloudflare` to verify Cloudflare's `_headers` and custom-404 handling specifically. Local verification does not prove that a remote account, custom domain, or production CDN is configured correctly; follow the chosen provider guide for those checks.

