StarryBio deploys to Netlify as a native static Astro site. The committed `netlify.toml` runs the canonical build and publishes `dist/`; Netlify reads the copied `dist/_headers` file for the shared security and cache policy. No Netlify CLI dependency, Astro adapter, Function, or runtime service is required.

## Prerequisites

- A GitHub, GitLab, Bitbucket, or Azure DevOps fork/copy of StarryBio.
- A Netlify account connected to that Git provider.
- StarryBio content configured in `config/starrybio.config.ts`.

The repository's `.node-version` selects Node.js 24, and `packageManager` selects pnpm 11.25.0 through Corepack. Netlify detects `pnpm-lock.yaml` and installs with pnpm. The stock project has no application environment variables, either build-time or runtime.

## Import and deploy

1. Push your configured StarryBio repository to your Git provider.
2. In Netlify, choose **Add new project > Import an existing project**, select the repository, and keep the repository root as the Base directory.
3. Netlify reads these committed settings:

   | Setting           | Value        |
   | ----------------- | ------------ |
   | Build command     | `pnpm build` |
   | Publish directory | `dist`       |
   | Node.js           | 24.x         |
   | pnpm              | 11.25.0      |

4. Do not add an Astro Netlify adapter or any environment variables for the stock site.
5. Deploy, then open the assigned `netlify.app` URL. Check `/`, an asset, a deliberately unknown path, generated downloads, and the browser console.

Astro emits `dist/404.html`, which Netlify automatically uses for unmatched static paths without a redirect rule. Astro also copies `public/_headers` to `dist/_headers`; Netlify consumes it to apply the CSP, browser security headers, and cache rules.

## Custom domain

Open **Domain management** for the Netlify project, add the intended domain, and follow Netlify's DNS instructions. Netlify provisions TLS after DNS validates. Then set the exact HTTPS address in `seo.canonicalUrl` (and `qr.url` if used), commit, and redeploy. Configure any `www`/root canonical redirect in Netlify rather than application code.

## Redeploy changes

Every push to the production branch creates a new production deploy; pull/merge requests normally receive Deploy Previews. After editing `config/starrybio.config.ts`, generated-asset settings, or public assets, commit and push so Netlify rebuilds the static output. You can also trigger a deploy from the Netlify dashboard.

If dashboard build settings override `netlify.toml`, remove the override or restore the values above. See [Troubleshooting](Troubleshooting) for header, asset, and 404 checks.
