# Finishora blog overlay restore

The previous commit on this branch incorrectly **replaced full article HTML with short stubs**, which caused large deletions of editorial text.

**Correct approach (only overlays):**
1. Keep every word of the existing `/earshelf/blog/*/index.html` from `main`
2. Inject `<figure class="blog-visual">` blocks from `finishora-image-overlay-manifest.json`
3. Update `og:image` / Twitter image to the cover slot
4. Do **not** rewrite titles, body copy, FAQ, or TOC

Full restored files with text preserved + figures injected are prepared and will be force-pushed over the stub files.

Kaboompics images load via `images.weserv.nl` proxy (direct CDN returns 403).
