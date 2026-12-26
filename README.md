# Finishora & WellGems marketing sites

Version-controlled source for the two Cloudflare Pages marketing sites:

| Folder | Live site | App it links to |
|---|---|---|
| `earshelf/` | https://web.finishora.app (earshelfweb.pages.dev) | https://finishora.app |
| `tapestry/` | https://web.wellgems.app (thetapestry.pages.dev) | https://wellgems.app |

## Domain layout

- Apex `finishora.app` / `wellgems.app` = the apps. The marketing CTAs
  (`LINKS.web`) link there, and the favicon/brand/OG image assets are served
  from the apex app origin.
- `web.finishora.app` / `web.wellgems.app` = these marketing sites. Canonical
  and `og:url` point at the `web.` subdomain.
- `www.finishora.app` / `www.wellgems.app` redirect to the apex (app) domain.
  That redirect lives in Cloudflare/DNS, not in this repo.

Each marketing site keeps its original self-contained homepage and legal pages. Finishora's static blog now lives under `earshelf/blog/`: the index is `/blog/`, each article is a directory with an `index.html`, shared styles live in `blog.css`, and editable Markdown source files live in `blog/content/`. Blog HTML is pre-rendered for crawlers and does not require client-side JavaScript or a build step. The baseline commit is a byte-for-byte mirror of the live sites as of 2026-12-17, before any copy edits.

## App links

Each homepage has a `LINKS` constant near the end of `index.html`
(`const LINKS={ios:'',android:'',web:''}`). Setting `web` to the app URL wires
every "Open web app" / "Use it on the web" CTA. Fill `ios`/`android` when the
phone apps ship; empty values keep their "Soon" labels.

## Deployment: hooking GitHub back to Cloudflare

The Pages projects (`earshelfweb`, `thetapestry`) are currently **direct-upload**
projects with no Git source. Cloudflare does not let you convert a direct-upload
project into a Git-integrated one in place, so there are two routes:

### Route A (recommended): GitHub Actions → wrangler deploy to the existing projects

Keeps the current `earshelfweb.pages.dev` / `thetapestry.pages.dev` subdomains.
`.github/workflows/deploy.yml` in this repo does this, but it is
**manual-trigger only** (`workflow_dispatch`) — nothing deploys automatically.

One-time setup by Abayomi:

1. Cloudflare dashboard → My Profile → API Tokens → Create Token →
   "Edit Cloudflare Workers" template (or a custom token with
   Account → Cloudflare Pages → Edit), scoped to the account.
2. GitHub repo → Settings → Secrets and variables → Actions → add:
   - `CLOUDFLARE_API_TOKEN` — the token from step 1
   - `CLOUDFLARE_ACCOUNT_ID` — from the Cloudflare dashboard sidebar
3. To deploy: GitHub repo → Actions → "Deploy marketing sites" → Run workflow →
   choose earshelf, tapestry, or both.

After that works, the workflow can be switched to deploy on push to `main`
(change the trigger) whenever Abayomi is ready.

### Route B: new Git-integrated Pages projects

Create new Pages projects connected to this repo (root directory `earshelf/` or
`tapestry/`, no build command). Downside: new `*.pages.dev` subdomains — the
current ones can't be transferred — so this only makes sense with custom
domains attached. Not recommended while the current subdomains are in use.

## Editing rules

Design is settled: copy edits are text-only unless Abayomi says otherwise.
Keep changes on branches and merge via PR so every wording change is reviewable
before it deploys.


## WellGems blog

The WellGems marketing site is served from `tapestry/` at
`https://web.wellgems.app`. Its live app remains
`https://wellgems.app`; do not swap these domains.

- Blog index: `tapestry/blog/index.html`
- Static article pages: `tapestry/blog/<slug>/index.html`
- Markdown source articles: `content/wellgems-blog/`
- Blog styles: `tapestry/blog/blog.css`
- Sitemap: `tapestry/sitemap.xml`

All eight supplied articles are included. Blog pages are static HTML with
canonical URLs on `web.wellgems.app`, BlogPosting and FAQPage structured data,
responsive tables, in-article contents links, related articles, and app CTAs
that point to `wellgems.app`. The uploaded article briefs referenced app
screenshots, but no screenshot files were supplied; those broken image
placeholders were omitted rather than publishing fake or missing images.

The marketing footer links to `/blog/`. Keep the blog URLs in the sitemap
when adding or removing articles.
