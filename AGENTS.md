# Project agent memory

This file is the project's committed home for project-intrinsic agent knowledge: build, test, release, architecture, and sharp-edge notes that should travel with the code.

- Add durable project-specific notes here as they are discovered through real work.

## The stack: hand-written static HTML plus `api/` functions

`index.html`, `projects.html`, `journey.html`, `blog.html`, `headshot.jpg`, `journey/`, `logos/`, `projects/`, `photography/`,
the root icons, and `robots.txt` / `sitemap.xml` at the repo root are the site, **live in
production on `jonathangong.com`** via Vercel zero-config. They are intentionally
hand-written, self-contained (inline `<style>`, inline `<script>`, inline SVG), and have
**no build step, no framework, no package.json, and no dependencies**. Do not add any —
a `package.json` in particular risks Vercel re-detecting the project as a framework build.

**This file and `README.md` used to call these pages a temporary preview that would be
deleted and replaced by a Next.js app. The owner rejected that on 2026-09-01** (`PRD.md`
decisions 58 and 59, which rewrote §6, §7.1 and §7.4 around it). There is no replacement
pending, and "it would be easier in a framework" is the exact argument that was overruled.

Each page duplicates the whole stylesheet and masthead, so any header or style change is an
N-way edit across every hand-written page. CI's `stylesheets-identical` rule fails if they
drift apart. A generated post page under `blog/` is in that set too but is never edited by
hand: `api/_lib/render.js` lifts the stylesheet and masthead out of `blog.html` at publish
time rather than keeping a copy, so a post is identical by construction — after a CSS change,
re-save each published post from `/admin` to regenerate it.
The mastheads legitimately differ — `index.html` does not wrap its own name in a self-link —
so they are not checked. The per-page `<head>` blocks differ on purpose too: every
description is distinct, and `journey.html` deliberately carries no canonical, Open Graph,
or structured data (`PRD.md` decision 38). Do not make the three heads uniform.

## The blog admin (`/admin`, `api/`)

Built 2026-09-01 on the static stack. `README.md` has the file map; `PRD.md` §6 and §7.1 have
the specification and decisions 58–62 the reasoning. The things that are not obvious from
reading the code:

**Three secrets, environment-only.** `ADMIN_PASSWORD`, `SESSION_SECRET`, `GITHUB_TOKEN` are
set in Vercel and must never appear in a committed file, in client-side JavaScript, or in a
response body. Never add a fallback default for one: a gate that works without its password
is worse than one that fails.

**All content I/O goes through the GitHub API, never the deployed filesystem** — `*.md` is
withheld from the deployment upload, and a just-committed file is not in the running
deployment anyway. `fs` has no place in `api/`.

**A post's state is its location**: `drafts/<slug>.md` unpublished, `blog/<slug>.md` +
`blog/<slug>.html` published. `.vercelignore`'s `*.md` is the *entire* reason a draft is
unreachable rather than merely unlinked, and it keys on the extension alone — a single
non-`.md` file in `drafts/` would be publicly served. CI's `drafts-not-servable` rule guards
that; do not narrow the pattern.

**Every write is one commit** via the Git Data API (`api/_lib/github.js`), because a
half-applied publish leaves a page listed with nothing behind it. The Contents API cannot do
this — it commits per file. A tree entry with a null sha deletes a path, and GitHub rejects
one for a path that is not in the base tree, so a change set is built from what
`posts.locate()` reports is actually there — never from an assumption that a draft exists.
A stub backed by git plumbing is more permissive here than the real endpoint: it takes a
create-tree entry with `sha: null` for a path absent from `base_tree`, where GitHub answers
422. Passing against a stub is therefore not evidence that a tree operation works — exercise
those against a preview deployment. `.github/scripts/test-api.js` refuses the absent delete
the way GitHub does, so keep that behaviour if the stub is extended.

**A slug is claimed, not overwritten.** `content.js`'s `claimSlug()` refuses with a 409 when
the caller is creating a post and the slug already holds one, in `drafts/` or `blog/`. The
server cannot tell a second post from a re-save of the first by looking at the repository,
so the editor says which it is doing — `create: true` while the slug field is still unfrozen
— and an edit keeps working exactly as before. Losing a post to a title coincidence is
recoverable only from git history, which is why this rejects rather than merges.

**The slug is the only untrusted input that reaches a path.** It is validated once, in
`api/_lib/posts.js`; every write path is built from it there. Nothing accepts a path from the
browser.

**Markdown is escaped, never passed through** (`api/_lib/markdown.js`). The public pages
carry no author-supplied scripts and CI enforces it; the editor must not become the hole in
that. It is deliberately narrow — do not grow it into a general Markdown engine. A post page
carries one `<script>` all the same, its JSON-LD block, and that is the one place a post's
own words reach the output without `escapeHtml`: they go through `render.js`'s
`jsonForScript()` instead, because an HTML parser ends a `<script>` at the first `</script`
whatever the JSON quoting around it. Valid JSON is not the same thing as safe in a script
element; `.github/scripts/test-api.js` pins both.

**`admin/` is exempt from the public design rules**, by name in `check-design-rules.py`'s
`EXEMPT_DIRS` and pinned by its tests — `PRD.md` §7.1 grants it. Post pages under `blog/`
are *not* exempt; they are public and fully checked. The one half that does not bind them is
the outbound-link allowlist (decision 61).

**`/admin` is kept out of search by its `noindex` tag alone.** It is named in neither
`robots.txt` nor `sitemap.xml`, and nothing links to it — a `Disallow` would suppress the
fetch that reads the tag while publishing the path in a file every crawler reads. That is the
same reasoning `robots.txt` already gives for `journey.html`.

## Binding visual constraints

`PRD.md` §9 is the specification and the owner has rejected several designs for unrequested
"improvement", so read it before changing anything visual. **Since 2026-12-25 the site follows
okfrank.com** (decision 68), which replaced the earlier panels, headshot, Work logos and
rounded Projects cards wholesale — the decisions describing those (41–53) are history, not
live rules. The short form: pure `#FFFFFF`, one system font stack, exactly three type sizes
(`--t-display` for the name, `--t-body`, `--t-small`), no shadows, gradients, rounded corners
or dark mode. Motion is permitted only alongside a `prefers-reduced-motion: reduce` block that
switches it off; CI's `reduced-motion` rule enforces the pairing.

Load-bearing details that look removable and are not:

- **The bio stream hides text only after the script has wrapped it** (`data-stream="ready"`),
  and the hide rule is gated on `html.js`. With no script, or with reduced motion, the bio is
  plain visible text. Start the stream from a timer, not `requestAnimationFrame` — rAF does not
  fire in a background or headless tab, which left the bio invisible.
- **A photo committed to `photography/` must lose every APP1–APP15 segment, ICC included** — Unsplash's
  files carry them and `no-image-metadata` refuses them. There is no ImageMagick on the owner's
  machine; rewriting the JPEG's segments with the standard library worked (decision 70).
- **`.tile-info` is the viewer's content and the no-script fallback at once.** Photo tiles have
  none; the viewer then shows the image alone. The script copies
  its markup into the `<dialog>`; without a script (or without `<dialog>` support, where the
  script drops `html.js`) it is laid out under each tile. Do not delete it as hidden dead markup.
- **The masthead is lifted out of `blog.html` into every post** by `api/_lib/render.js`, inside
  `.page`. That is why `.page` is full width and holds everything *after* the header to the
  measure, and why the inner-page name is a `<p>` (a post's `<h1>` is its title). Only
  `index.html` carries `is-fixed`, the blend mode and the scroll shrink; the shrink is a
  `transform: scale()`, not a font-size change, which would make a fourth type size.
- **A link to another site opens in a new tab** (`target="_blank" rel="noopener noreferrer"`, PRD decision 78); links between the site's own pages and `mailto:` links do not. `api/_lib/markdown.js` does the same for links in posts.
- **Links carry negative horizontal margin to cancel their hover padding**, so punctuation sits
  flush. A link that is a layout box (the name, the small rows) resets the margin.
- `logos/` and `headshot.jpg` are no longer shown on any page. The headshot is still the
  Open Graph image; the logos are unused and kept only because removing them was not asked for.

Three further prohibitions bind this site as owner decisions rather than §9 text, so do not
expect to find them there: **zero external requests** (no web fonts, no CDN, no external
CSS/JS — a `<link>` is permitted only for a same-origin canonical or icon, decision 37),
no phone number anywhere, and **no committed image may carry embedded
metadata** — GPS and EXIF are stripped before an image lands, non-optionally, because this
repository is public and an unstripped commit publishes the owner's locations permanently into
git history (`PRD.md` §7.3, §8, decision 33).
CI's `no-image-metadata` rule fails the build on anything that still carries it, and the strip
is a manual step, done with exactly this command:
`magick <in> -auto-orient -strip -resize '1600x1600>' -quality 82 <out>`.
`-auto-orient` must come before `-strip`, because stripping removes the EXIF orientation tag
and a plain `-strip` therefore leaves a phone photo rotated on the page.
That invocation produced the seven `journey/` photographs, so it is recorded history rather
than a suggestion: do not substitute another tool, add flags, or reorder it.
It is the procedure, not a stopgap: `PRD.md` §7.3's `sharp` pipeline presumed a build step
that decision 58 removed, and its variant steps are now suspended by owner decision rather
than pending (decision 66), so nothing is coming to subsume it.
The root icons are the one image pair it does not describe — `favicon.ico` (16/32/48) and
`apple-touch-icon.png` (180x180) are cropped from `headshot.jpg` tighter than the on-page
circle, because a head-and-shoulders photo is unreadable at 16px. They were produced with
`magick headshot.jpg -auto-orient -strip -crop 440x440+115+55 +repage` into a working file,
then resized; the `-auto-orient` before `-strip` ordering is the same and non-negotiable.
Regenerate them only if the headshot itself changes.
The `projects/` screenshots follow the same rule with the display size as the resize geometry:
`magick <in> -auto-orient -crop <geom> +repage -strip -resize 1080x450 -quality 82 <out>`, the
crop being what brings each source to the shared 12:5 ratio the three cards need (decision 45).
The three sources live outside this repository and only the stripped results are committed. The
**Chalk source was a full-desktop capture and its crop is a privacy crop, not a composition
choice**: the discarded region held browser chrome, the macOS dock, and a video-call overlay
showing two identifiable bystanders. Do not widen that crop, re-derive `projects/chalk.png`
from a fuller frame, or restore the removed area — the in-app "Nico" tutor avatar that remains
is product UI and is the only face the file may carry.
The patient names visible in `projects/patientscope-ai.png` are **owner-confirmed synthetic
placeholders** (decision 55), confirmed before the file shipped because git history is public
and permanent. That file ships exactly as committed — do not re-crop, blur, or re-export it, and
do not re-open the question. It is a confirmation, not a licence: the next screenshot showing
anything that reads as personal data needs its own, on the same terms.

The `logos/` company marks are the other exception, and they split by file type. The two rasters
(`996-ventures.png`, `scottylabs.png`) take the strip command with the same flag order
(`magick <in> -auto-orient -strip ... -quality 82 <out>`), but the resize geometry is the display
size, not `1600x1600>`. The two SVGs (`corgi.svg`, `scurry.svg`) are text files, so `magick` is
the wrong tool for them and `no-image-metadata` does not reach them either — the checker's
`IMAGE_SUFFIXES` is `.jpg`/`.jpeg`/`.png` only, so nothing in CI polices an SVG. Clear a committed
SVG by reading it: no `<metadata>` block, no generator comment, and no external `href`, which
zero external requests would forbid anyway. Two marks carried a file-level defect that had to be
corrected before they were usable, and the corrections are recorded in decision 41 rather than
repeated here. Do not recolour, crop, or restyle a mark: using it as published is what keeps
nominative use of an employer's logo straightforward.
Make the change asked for and nothing else.

Most of these are enforced in CI by `.github/scripts/check-design-rules.py`, which runs on
every push and pull request. Run it locally before pushing a visual change; a failure names
the rule and where it fired. It is a guard, not the specification — `PRD.md` §9 is.
`.github/scripts/test-design-rules.py` runs beside it in the same job and pins the parts of
the checker that are easy to loosen by accident — which `<link>` elements
`zero-external-requests` permits (`PRD.md` decision 37), that no selector may carry a
`border-radius` and that motion needs its reduced-motion opt-out (decision 68), and, since the checker started *discovering* public pages
rather than listing three, that post pages fall inside the walk and `admin/` falls outside
it. The rules that scan for declarations read `css_lines_of()` — `<style>` contents and
inline `style=` values — and not the raw page, because a post's body is prose and rendered
code blocks and a post *about* `transition:` breaks nothing; widening them back to the whole
page would fail CI on a live post after the publish commit had landed. `node
.github/scripts/test-api.js` is the third check in the same job and covers the `api/`
functions against a stub GitHub API. Run all three.

Outbound links are allowlisted by destination in that script (`ALLOWED_LINK_PREFIXES`), so
any new absolute `href` on a hand-written page fails CI until it is added. The gate is
deliberate: a destination goes on the list only once the owner has confirmed it, and the
confirmation is recorded in the `PRD.md` decision log. Never add a guessed URL to clear the
check — leaving the text unlinked is the correct outcome for an unconfirmed destination.
The allowlist does **not** apply to a post under `blog/` (decision 61): a post's links are
typed by the owner in the editor, so they are confirmed by construction and the list would be
a false gate. Every other part of `zero-external-requests` binds a post page exactly as it
binds the front door — do not read the one exemption as a general one.

Post prose adds two live trade-offs that look like oversights and are not (decision 62).
`<code>` and `<pre>` declare a size from the site's own three and **no `font-family`**: §9
says "One family" and the checker fails a second declaration, so the face is left to the
browser's default for those elements. A blockquote is set off by **indent alone**, deeper
than a list, because §9 forbids borders-as-styling and a second text colour. Both are the
owner's to revisit; neither is yours to "fix".

## Maintaining this file

Keep this file for knowledge useful to almost every future agent session in this project.
Do not repeat what the codebase already shows; point to the authoritative file or command instead.
Prefer rewriting or pruning existing entries over appending new ones.
When updating this file, preserve this bar for all agents and keep entries concise.
