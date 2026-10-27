# Joan Dworkin — portfolio website

Plain static site (no build step), hosted on Cloudflare (Workers static assets), edited by Joan through Claude in the Claude desktop app.

**How changes flow:** Joan asks Claude → Claude edits `public/content/*.json` (and images) → she reviews in the desktop app's Preview panel (`.claude/launch.json`, `python3 -m http.server`) → she says "publish" → Claude commits and pushes to `main` → Cloudflare deploys in about a minute.

| Path | Purpose |
|---|---|
| `public/` | Everything served on the web |
| `public/content/artworks.json` | Mediums (`groups`) → galleries (`series`) → pieces: order, titles, details, sold status |
| `public/content/site.json` | Name, bio, contact, extra pages in the menu |
| `public/pages/` | Extra pages Claude builds from Joan's Apple Pages designs (from `templates/page.html`) |
| `public/assets/style.css` | Look — theme tokens in `:root` |
| `public/assets/site.js` | Renders the page from the JSON |
| `tools/check.py` | Validates content and images (stdlib only) |
| `tools/prepare-image.sh` | HEIC→JPEG, resize to 2000px, strip EXIF/GPS (macOS `sips` + `exiftool`) |
| `CLAUDE.md` | Claude's rules for working with Joan |
| `.claude/skills/` | `add-art`, `page-from-pages`, `preview`, `publish`, `undo` |
| `.claude/settings.json` | Pre-approved safe commands; force-push/reset denied |
| `drop-files-here/` | Joan's inbox for photos and Pages exports (git-ignored) |
| `wrangler.jsonc` | Cloudflare config — serves `public/` |

Local preview without Claude: `python3 -m http.server 8080 --directory public` → http://localhost:8080

Matthew: edit from your own machine as usual; Claude pulls at the start of each of Joan's sessions and rebases before publishing.
