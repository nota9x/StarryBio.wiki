StarryBio deploys to Vercel as a native static Astro site. The committed `vercel.json` tells Vercel to install with pnpm, run the canonical build, publish `dist/`, and apply Vercel's translation of the shared security/cache headers. No Vercel CLI dependency, Astro adapter, function, or runtime service is required.

## Prerequisites

- A GitHub, GitLab, or Bitbucket fork/copy of StarryBio.
- A Vercel account connected to that Git provider.
- StarryBio content configured in `config/starrybio.config.ts`.

Vercel currently supports Node.js 24.x and uses it for the repository's compatible `engines.node` range. The repository's `packageManager` field selects pnpm 11.25.0. The stock project has no application environment variables, either build-time or runtime.

## Import and deploy

1. Push your configured StarryBio repository to your Git provider.
2. In Vercel, choose **Add New > Project**, import the repository, and keep the repository root as the Root Directory.
3. Vercel should detect Astro. The committed settings are:

   | Setting          | Value                            |
   | ---------------- | -------------------------------- |
   | Framework        | Astro                            |
   | Install command  | `pnpm install --frozen-lockfile` |
   | Build command    | `pnpm build`                     |
   | Output directory | `dist`                           |
   | Node.js          | 24.x                             |

4. Do not add an Astro Vercel adapter or any environment variables for the stock site.
5. Deploy, then open the assigned `vercel.app` URL. Check `/`, an asset, a deliberately unknown path, generated downloads, and the browser console.

Astro emits `dist/404.html`; Vercel automatically serves that file with a 404 response for unmatched static paths. `vercel.json` applies the same CSP and browser security headers as `public/_headers`, plus equivalent cache policies for the root HTML, `404.html`, hashed Astro assets, and authored assets.

## Custom domain

Open the Vercel project, go to **Settings > Domains**, add the intended hostname, and follow the displayed DNS instructions. Vercel manages TLS after the DNS records validate. Then set that exact HTTPS address in `seo.canonicalUrl` (and `qr.url` if used), commit, and redeploy. Configure any `www`/root canonical redirect in Vercel rather than application code.

## Redeploy changes

Every push to the production branch creates a new production build; other branches normally create preview deployments. After editing `config/starrybio.config.ts`, generated-asset settings, or public assets, commit and push so Vercel rebuilds the static output. You can also redeploy a commit from the Vercel dashboard.

If a dashboard override disagrees with `vercel.json`, remove the override or restore the values above. See [Troubleshooting](Troubleshooting) for header, asset, and 404 checks.

