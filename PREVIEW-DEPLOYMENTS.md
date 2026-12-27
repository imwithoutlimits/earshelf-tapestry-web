# Preview deployments

Both Pages projects (finishora-marketing root `earshelf/`, wellgems-marketing
root `tapestry/`) build from this repo: preview deployments = all branches,
PR comments enabled. Preview URL pattern:
`https://<branch>.<project>.pages.dev` plus per-deployment hash URL in the
Cloudflare PR comment.

Rule (Abayomi, 2026-12-27): nothing merges until the preview link has been
sent, reviewed, and approved. If a preview/production deployment sits
"queued/idle", check for stale queued deployments clogging the single
concurrent build slot before merging anything else.
