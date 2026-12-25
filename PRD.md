# Jonathan Gong — Personal Website PRD

- **Project:** `jagong-cmu/personal-website` (public)
- **Owner:** Jonathan Gong
- **Status:** Visual direction approved (§9, decisions 27–30). The hand-written static site
  is **live in production on `jonathangong.com`**, and as of 2026-09-01 it is the
  architecture rather than a preview of one (decision 58): §7.1 is rewritten around it and
  the Next.js rebuild is dropped. The blog admin is built at `/admin`, behind a password
  (decision 59). `README.md` covers the layout.
- **Date:** 2026-08-18, last revised 2026-09-01
- **Source:** Derived from a four-round requirements interview. Every decision below traces to the log in §13.

---

## 1. Purpose

A personal site that does two jobs at once, in a deliberate order.

1. **Convince a recruiter in thirty seconds.** A hiring manager or recruiter lands, sees who Jonathan is, where he's worked, what he's built, and what he's won, and comes away willing to make contact.
2. **Show the person behind the résumé.** Anyone who stays longer gets a photographic, chronological account of his life that no résumé can carry.

The structural principle that resolves the tension between those two jobs: **front door and deep room.** The homepage is a tight, professional, scannable front door that could sit beside any strong CMU portfolio without apology. The personal material lives in rooms a visitor walks into on purpose. The two never compete for the same screen.

## 2. Audience

| Priority | Audience | What they need |
|---|---|---|
| 1 | Recruiters, hiring managers | Credibility fast: roles, outcomes, proof of ability, a way to make contact |
| 2 | Interviewers preparing for a conversation | Depth on specific projects, something human to open with |
| 3 | Peers, friends, future self | The Journey; the writing |

## 3. Non-goals

Explicitly out of scope. Each was considered and declined.

- **No downloadable résumé PDF.** Owner's decision. Accepted consequence: application flows that require a file upload get nothing from this site.
- **No CMS, no database.** All content is files in the repository.
- **No admin editing of work or projects.** Those are file edits. Only blog and Journey — the content that grows without bound — earn a management interface.
- **No auto-sync of projects from GitHub.** Curation beats completeness; the public repos include scratch work that would weaken the page.
- **No showcase-tier motion.** No parallax, no custom cursor, no animated hero.
- **No contact form, analytics dashboard, or other admin operations in v1.** Each is a separate future project.

## 4. Information architecture

**The front door is a tabbed shell, not a long scroll.** One persistent header — name,
one line, links — with a row of plain text tabs beneath it. Clicking a tab swaps the
content area in place. Each tab carries its own URL so it can be linked and bookmarked.

```
/                 Front door shell. Opens on About.
  /#about         About — four short paragraphs
  /#work          Work experience
  /#projects      Projects
/journey.html     Era-chaptered photographic timeline  [noindexed]
/blog.html        Post index → /blog/<slug>.html
/admin            Password-gated content management  [noindexed, nofollow]
```

Only ONE section is on screen at a time. Nothing stacks. A visitor who wants work
experience clicks Work and sees work experience on an otherwise empty page.

Journey and Blog sit in the same tab row but are full destinations rather than panels,
because they are long-form and scroll on their own.

The URLs above are the shipped ones. That block used to give the extensionless shape the
Next.js rebuild would have moved to (`/journey`, `/blog`, `/blog/[slug]`); decision 58
retired the rebuild, no `vercel.json` rewrites anything, and `sitemap.xml` and every
masthead name the `.html` paths. Changing them now would break links already in the wild.

**A post's slug is `^[a-z0-9]+(-[a-z0-9]+)*$`, at most 80 characters.** It is validated in
one place, `api/_lib/posts.js`, because every write path in the admin is built from it — an
unvalidated slug would be a path-traversal hole, not merely an ugly URL.

## 5. Content model

All content is Markdown or structured data files committed to the repository — MDX went with the framework that would have read it (decision 58). There is no database anywhere in this system.

### 5.1 Work experience — file-edited
Company, role, date range, and one to two sentences of prose describing the work. No bullet
lists and no required metrics: the entry is a short qualitative description, and an entry with
little to say is allowed to be short rather than padded. This rewrites the earlier "two to three
lines written as outcomes with concrete numbers" rule on the owner's explicit instruction of
2026-08-20 (decision 35), which also removed the numbers already on the page.

An entry may also carry the **company's own logo** beside the company name, in full colour
(§9's 2026-08-21 exception, decision 41). It is optional by construction: a company whose
logo URL the owner has not confirmed carries none, and decision 30's no-guessed-URLs rule
applies to a logo source exactly as it does to a link. The mark sits in a fixed-width column
reserved on the entry, so every company name shares one left edge and an entry with no mark
holds the same indent with its slot simply empty (decision 42). That empty slot is the correct
outcome and is never filled with a placeholder, an initial, or a generic glyph. The column is
40px wide on the owner's instruction of 2026-08-24 (decision 44), which is why the entry is a
two-column grid rather than an image inline in the title.

### 5.2 Projects — file-edited, hand-curated
Name, one-line summary, description, tech, links (repo, live). The description is prose with no
bullet lists and no required metrics (decision 35), condensed to **one sentence** on 2026-08-25
so it reads as a hover caption (decision 50) — that is where Projects now departs from §5.1's
one-to-two-sentence form, and only in length.
The set is curated and settled at **three** projects — ManuAI, PatientScope AI, and Chalk — after
the owner removed Poker Bot and the C0 Virtual Machine on 2026-08-25 (decision 46). That supersedes
both the earlier guess at which public repositories would be featured and the five-project set the
root static preview shipped with. An entry carries its own award mention where one applies, which is
where the confirmed award now lives (decision 39).

A Projects entry is a **rounded image card** (§9's 2026-08-25 exception, decisions 45, 48–52
and 53). At rest the card is the screenshot and nothing else: the image fills it edge to edge
and the card's `border-radius` clips it, with a hairline border around the whole thing and
nothing else drawn — no shadow, no gradient, no fill, no motion. The title, meta, description,
and any `.entry-links` row live in an **overlay revealed on hover**, over a flat translucent
white scrim.

The reveal is not hover-only, because a visitor who cannot hover must still learn what all
three projects are:

- **Keyboard.** `:focus-within` opens the overlay, so tabbing to a card reveals its
  description. A card with no focusable descendant — one with no confirmed link — carries
  `tabindex="0"` so it still takes a tab stop.
- **Touch.** The permanent layout is the **default** and the overlay is the enhancement. A
  card only withholds its text where `@media (hover: hover) and (pointer: fine) and
  (min-width: 768px)` matches; on every touch device at any width, and in any hovering
  window below the floor, the title, meta, description, and links sit permanently beneath
  the image, unscrimmed. Nothing is tap-to-reveal. The gate is capability-first because
  width alone answered the wrong question — an iPad reports a wide viewport and no hover —
  and the 768px floor is measured, not chosen for tidiness (decision 53).
- **Screen readers.** The title and description are real markup in the DOM at all times,
  hidden only visually (`opacity`), never `display: none`, `visibility: hidden`,
  `aria-hidden`, CSS `content`, or script. A screen reader reads all three with no
  interaction.

That hidden text is therefore live markup with a live interactive state behind it, not
leftovers — do not read it as dead and delete it.

Each description is **one sentence**, tight enough to read as a hover caption; the
`.entry-meta` date-and-stack line is already short and sits in the overlay with the title.
Condensing means cutting, never embellishing: no capability, metric, or claim is added that
the longer prose did not already carry, and ManuAI's 1st-place hackathon result survives the
cut because it is the strongest credential on the page (decision 50).

The cards lay out **one per row at full measure**, stacked with the panel's 24px rhythm.
Three across was measured and rejected: each image rendered about 234x97 and was unreadable,
which defeats the point of showing an image at all (decision 51).

The image convention:

- The screenshot lives in `projects/` at the repository root, committed and referenced
  relatively. Zero external requests is not relaxed for it: a project's own site is never
  hotlinked and no thumbnail is fetched from a third party. A YouTube destination is a plain
  `<a href>` and never an embedded player or an iframe.
- It is **stripped of embedded metadata like every other committed image** (§7.3, §8,
  decision 33) and carries explicit `width`/`height` attributes so the cards do not reflow
  as the images load.
- All the images share **one aspect ratio and one pixel size** so the cards read as the same
  kind of object down the column. Nothing is letterboxed or distorted to reach it: an image
  that does not fit the ratio is re-cropped, never stretched.
- Each `<img>` carries **`loading="lazy"`**. The three screenshots total 762KB and the
  Projects panel is `display: none` until its tab is opened, which does not by itself stop
  an `<img src>` from being fetched; lazy-loading defers them until the panel is shown, so a
  visitor who never opens Projects never pays for them (decision 54).
- Each `<img>` carries a **real `alt`** describing what the screenshot shows. This is the
  opposite of the Work logos, which carry `alt=""` because the company name repeats them as
  adjacent text; here the image says something the prose does not.
- The **whole card is the click target** for a project with a confirmed destination, but the
  visible link stays on the title text (decision 29) — the title's `<a>` stretches an empty
  `::after` over the card rather than the prose being wrapped in an anchor. A project with no
  confirmed destination has no anchor at all, so nothing in its card takes a pointer cursor or
  implies a click; its overlay still opens on hover and focus like the others. Decision 30's
  no-guessed-URLs rule governs which is which.

### 5.3 Blog — admin-managed
Frontmatter: **title, date, summary** — three keys, one per line, each value a JSON string so
a colon or a quote in a title needs no escaping rules of its own (`api/_lib/posts.js`). There
is no slug key and no draft flag: the slug is the filename and a post's state is its location,
`drafts/<slug>.md` unpublished and `blog/<slug>.md` published (decision 60). No cover image
field exists while the image pipeline is unbuilt (§6, §7.3). Body is Markdown, converted
server-side by `api/_lib/markdown.js` — deliberately a narrow converter, not MDX and not a
general Markdown engine. **Ships empty.** Posts are occasional and go up when one is
written; there is no post required at launch (decision 34).

### 5.4 Journey — admin-managed
Grouped into **eras** — chapters such as childhood, high school, each CMU year. Each entry carries:

- a **date range**, not a single date, so a season and a moment are both expressible
- a title and short narrative
- a **photo cluster** (the entry's reason for existing)
- an **entry type**, distinguishing personal moments from work/professional milestones

**Work experience also appears on the Journey**, styled as a visually distinct entry type. This is the central argument of the section: the internships and the hackathons and the family photographs are one life on one line. Work is still presented seriously and separately on the front door.

> **Open branch.** The precise visual and structural treatment of the Journey is deliberately unsettled — see §11.1.

## 6. Admin

Scope is content only: **blog posts and Journey entries.** Blog posts are built and live at
`/admin`; Journey entries are not yet.

- **Sign in with a password**, held in the `ADMIN_PASSWORD` environment variable. Owner's
  decision 2026-09-01, decision 59 — it replaces the GitHub OAuth this section used to
  specify, and the sentence it replaces was *"No password exists anywhere in this system to
  be leaked, guessed, or reused."* **That sentence is no longer true, and the difference is
  not cosmetic.** A password can be guessed, phished, reused from another site, or read out
  of a note; a GitHub identity restricted to one account cannot be any of those. The thing
  behind it publishes to a live site under the owner's real name. The owner was told this
  plainly and chose the password anyway, to avoid an OAuth app and a second login. What
  stands in for the lost property is the strength of the password itself and nothing else —
  see decision 59 for what was built around it and what those defences do not do.
- Create, edit, delete, and save drafts. A **new** post whose slug is already taken is
  refused with a 409 rather than written over the post that holds it (decision 63);
  editing one that has already been saved is unaffected.
- Publishing writes the post's page, its Markdown source, `blog.html`, and `sitemap.xml`
  back to the repository as a **single batched commit** via the GitHub API, then triggers a
  redeploy. A post is live roughly forty seconds after publish. The single commit is not a
  tidiness preference: a half-applied publish would leave a page listed with nothing behind
  it, or reachable and unlisted, for as long as the gap between commits lasted.
- **All content reads and writes go through the GitHub API, never the deployed
  filesystem.** Two independent reasons, either sufficient: `.vercelignore` withholds
  `*.md` from the deployment upload, so a post's source is not in the deployment at all;
  and a file committed a moment ago is not in the *currently running* deployment either.
- Image upload with an automatic pipeline (§7.3) is **not built**, and §7.3's variant steps
  are suspended rather than pending (decision 66). An image in a post is therefore committed
  by hand, and §7.3's stripping requirement applies to it exactly as it applies to a Journey
  photograph.

The consequence worth stating plainly: because content is committed to git, the site inherits free version history, free backups, free rollback, and content that stays readable and portable long after any framework decision made here has expired.

## 7. Technical architecture

### 7.1 Stack
**Hand-written static HTML, plus Node serverless functions in `api/`, deployed on Vercel
zero-config.** Owner's decision 2026-09-01, decision 58. There is no framework, no build
step, no bundler, and no `package.json`; `api/*.js` are CommonJS files using only Node's
standard library and `fetch`.

This replaces the Next.js (App Router) + MDX + Tailwind stack this section used to specify.
That stack was chosen because "the admin is a genuine application with authentication,
uploads, and an editor", and the reasoning was sound — it was simply overruled. The owner
read the plan and said: *"can we not build the admin panel without changing the stack? i
like to keep the simplistic html pages."* The admin was then built the plain way and the
premise turned out not to hold: authentication is one signed cookie, the editor is one
`<textarea>`, and the whole thing is about a thousand lines with no dependencies at all.

**What that costs, stated plainly.** Every page carries its own copy of the whole
stylesheet, so a style change is an N-way edit — CI's `stylesheets-identical` rule is what
makes that safe rather than merely documented. There is no component model and no type
checking. A published post page is generated rather than hand-written, so it takes its
stylesheet and masthead from `blog.html` at publish time instead of carrying a fourth copy
that could drift.

**Zero dependencies, and the reason.** Adding a `package.json` risks Vercel re-detecting the
project as a framework build, which would put the public pages through a pipeline they do
not need. Plain `fetch` reaches the GitHub REST API with no library.

**No animation library.** §9 forbids motion, so nothing like Motion/Framer is included.

**No web fonts and no typeface pairing.** §9 mandates a plain system font stack. This
supersedes the earlier "deliberate typeface pairing" line, which belonged to the voided
editorial direction.

**The ADMIN is exempt from §9** — `/admin` is private and authenticated, and §9 governs the
public site's appearance, not a tool only the owner ever sees. The exemption is written into
`.github/scripts/check-design-rules.py` by name (`EXEMPT_DIRS`) so that the admin is
*excluded on purpose* rather than merely uncovered, and its own tests pin that. It must not
leak into any public route: generated post pages under `blog/` are public and are checked
like every other page, `stylesheets-identical` included. ~~shadcn/ui is permitted in the
admin~~ — moot under decision 58, which removed the build step a component library needs.

Nothing is included for its own sake.

### 7.2 Storage
**Images live in the repository.** Vercel Blob is unavailable — the account is at its ceiling. Storing images in git collapses the system to one login, one store, one backup, one location, and removes every third-party free tier that could be revoked or exhausted.

Sizing: a web-optimized 1600px photo is roughly 200KB, so 300 photos is about 60MB and 1,000 is about 200MB. Comfortable well past the expected volume. **Watch item:** if the library grows past roughly 500 photos, revisit — build times climb with repository size, and Cloudflare R2 (10GB free, no egress charges) is the migration target.

### 7.3 Image pipeline
Every step runs before an image is committed, never per-request:

1. **Strip GPS and EXIF metadata — always, non-optional.** Phone photos embed exact coordinates; a public timeline of geotagged images published under a real name discloses where the owner lives and studies.
2. ~~Generate fixed-width AVIF/WebP variants with sharp.~~ **Suspended — decision 66.**
3. ~~Serve as static files via plain `srcset`.~~ **Suspended — decision 66.**

**Step 1 is unchanged and still binds every image in this repository.** It is satisfied today
by the exact `magick` invocation `AGENTS.md` records, run by hand before a file lands, and
CI's `no-image-metadata` rule fails the build on anything that still carries metadata — so
the requirement is structural rather than dependent on whoever adds the next photo (§8,
decision 33). It cannot be disabled or deferred.

**Steps 2 and 3 are suspended deliberately, and this is the record of that, not a to-do.**
They presume a build step, and decision 58 removed it: sharp is a dependency and would need
the `package.json` that decision refuses. The contradiction was put to the owner on
2026-09-01 and the owner chose to ship without them (decision 66). **What the suspension
costs:** there are no pre-generated responsive variants, so an image is served at whatever
size it was committed at, and the `-resize` in the manual `magick` invocations `AGENTS.md`
records is the only sizing this site does. Re-specifying variant generation without a build step is an owner decision to
take, and the condition for taking it is image-heavy content that actually demands it — not
the fact that this section once described a pipeline.

**Vercel's runtime image optimizer is never invoked**, and the suspension does not relax
that. It is metered on the Hobby plan, the account already carries eight projects, and a
photo-heavy Journey is precisely the workload that would exhaust it. Every image is a plain
static file served from its committed path, so nothing routes through the optimizer.

### 7.4 Rendering
Static files for all public routes — hand-written for the front door, Journey, and blog
index, generated at publish time for a post page. The admin is a static page too; what is
dynamic behind it are the functions in `api/`, which are authenticated on every request
(§6, decision 59).

### 7.5 Domain
`jonathangong.com` is registered and connected. Apex and `www` both resolve, and the
hand-written static site (`README.md`) serves from it through Vercel. Verified live
2026-08-20.

### 7.6 Discoverability metadata
Distinct per page and never copied from another page. Decision 58 left this to two
mechanisms rather than a framework's: the `<head>` of a hand-written page is written once by
hand, and a post page's `<head>` is generated from the post's own frontmatter by
`api/_lib/render.js` at publish time. `stylesheets-identical` binds the stylesheets, not the
heads — they differ on purpose:

1. **Per-page `description`, `author`, Open Graph, and Twitter card.** One description reused
   across the site is not acceptable — every public route describes itself. A post page gets
   its `description`, `og:*` and `twitter:*` values from its summary and title, with the
   domain written out in full because nothing resolves a relative URL for it.
2. **A per-page canonical URL on the apex.** Apex and `www` both serve 200 (§7.5), so without
   one, search engines may treat the two as duplicates of each other.
3. **`Person` structured data**, inline in the document so it costs no request: name, url,
   image, description, `alumniOf`, and `sameAs` listing **only destinations the owner has
   confirmed**. Decision 30's no-guessed-URLs rule governs structured data exactly as it
   governs links.
4. **`robots.txt` and `sitemap.xml` at the root.** There is no route list to generate them
   from, so both files are written by hand for the hand-written pages. What could otherwise
   be silently omitted is a post, and publishing adds its URL to `sitemap.xml` in the same
   commit that writes the page (§6). Neither file names `/admin` (§8).
5. **Icons at the root convention paths** — `/favicon.ico` and `/apple-touch-icon.png`.
   Browsers and iOS request both with no markup at all, so the icon survives any change to
   the `<head>`. Both sit at the repository root, which is the path each is asked for.

**The Journey is excluded from all of it and must stay crawlable.** It gets no canonical, no
Open Graph, no structured data, and no sitemap entry (§8). It is deliberately **not**
`Disallow`ed in `robots.txt`, and that is not an oversight to correct: a disallowed page is
never fetched, so its `noindex` is never read, and the bare URL can still be indexed from
inbound links. Blocking the crawler would make the exclusion weaker, not stronger.

## 8. Privacy and safety

- **The Journey is excluded from search engines**, so it will not surface in a search for the owner's name. It carries `noindex` and is left out of `sitemap.xml`; it is deliberately **not** `Disallow`ed in `robots.txt`, because a page that is never crawled never has its `noindex` read (§7.6, decision 38).
- **Accepted risk, and now a live condition rather than a future one.** The Journey is publicly reachable today at `jonathangong.com/journey.html`, carrying real photographs of the owner. `noindex` does not restrict anyone holding the URL, and scrapers routinely ignore it. There is **no per-entry private switch** in v1 — every uploaded photo is effectively public to anyone who has ever been sent the link. Adding per-entry visibility later is a retrofit; the option was offered and declined, and that decision stands.
- **GPS stripping is automatic and cannot be disabled.**
- The admin route is `noindex, nofollow` and gated on a password (§6, decision 59). It is
  kept out of search the same way `journey.html` is and for the same reason: by a `noindex`
  tag on a page that stays crawlable, never by a `robots.txt` disallow. A disallowed page is
  never fetched, so its tag is never read, and `robots.txt` and `sitemap.xml` are both files
  every crawler and scraper reads — naming `/admin` in either would publish the path while
  suppressing the fetch that reads the tag. It is therefore named in neither, and nothing on
  the public site links to it; `check-design-rules.py` asserts all three.

## 9. Visual direction

**After okfrank.com.** Rewritten on 2026-12-25 on the owner's instruction to redesign the site
as a replica of okfrank.com's style (decision 68). The previous "Plain. White. Empty."
specification, its exceptions, and the decisions behind them (36, 41–53, 56–57) describe a
design that no longer exists; they stay in the log as history and bind nothing.

What the design is:

- **The name runs across the top edge**, first name at the left inset and last name at the
  right, at display size. On the home page it is fixed over everything with
  `mix-blend-mode: difference`, so it reads black on white and inverts over images, and it
  shrinks once the page scrolls. On inner pages it scrolls away and links home.
- **The bio is the front door.** Three short first-person paragraphs, set large, filling the
  first screen and centred in it. It streams in a word at a time on load; a link arrives whole.
  Work history lives in the bio as inline links, not as a list.
- **One quiet row of small links** sits at the foot of the first screen: email, LinkedIn,
  GitHub, Projects, Journey, Blog, and the local time in Pittsburgh.
- **Below the bio, the owner's photographs** fill a grid of square tiles, three across, each
  photo contained within its square whatever its shape. A tile opens the photo full screen on
  white. They are a curated selection from the owner's Unsplash profile, committed to
  `photography/` with every metadata segment stripped (decision 70).
- **Projects have their own page**, `projects.html`: the screenshots two across at the
  measure, each opening the same full-screen viewer with its title, meta and one-sentence
  description. Without a script, that text sits under each screenshot.
- **Inner pages** (Projects, Journey, Blog, posts) keep the name across the top and set their
  content at the same measure and sizes as the bio.

Hard rules, each enforced in CI where a rule can be:

- **Background is pure white** (`#FFFFFF`). No dark mode.
- **One system font stack**, no downloaded fonts. **Exactly three type sizes**: the name
  (64px), the body (`clamp(20px, 1.85vw, 28px)`), and the small row (13px), each one token, with
  smaller values on phones.
- **Colour is near-black (`#111111`) on white, plus one grey (`#767676`) for metadata.** Links
  are ink with a faint underline rule and fill solid ink, text turning white, on hover.
- **No shadows, no gradients, no rounded corners.** Every element is square.
- **Motion is allowed, and only with an off switch.** The stream, the name shrink, the link
  fill and the viewer fade all stop under `prefers-reduced-motion: reduce`.
- **Zero external requests**, as before (decision 37).

## 10. Delivery plan

**Two drops.** The public site is live and ships continuously from here; the admin is a
separate later drop. This supersedes the original single-deployment rule — captain's
instruction 2026-08-20, exercising the overrule the earlier plan explicitly held open
(decision 32).

| Stage | Output | State |
|---|---|---|
| 1 | Three visual directions — front door + one Journey screen, side by side | **Closed 2026-08-19.** Owner approved plain/white/empty; §9 is the result |
| 2 | Public site built: front door, /projects, /journey, /blog | **Live** on `jonathangong.com` and shipping continuously. Since decision 58 these hand-written pages are the architecture rather than a preview of one, and no rebuild is pending |
| 3 | Admin built: auth, editor, image pipeline, commit layer | **Blog admin built 2026-09-01** on the static stack, with a password gate (decisions 58 and 59): write, draft, publish, edit, unpublish, delete, all from `/admin`. Journey entries and the image pipeline are still to do |
| 4 | Real content in, domain connected | Domain connected 2026-08-20. Real front-door and Journey content is in; the blog ships empty by choice (decision 34) |

Stage 2's row read differently until 2026-09-01: what was live was called a preview, and §7
described a Next.js replacement for it. Decision 58 closed that — the hand-written pages are
the architecture now, §7.1 is rewritten around them, and there is no replacement pending.

## 11. Open items

### 11.1 Journey shape — deliberately open
The precise structure and visual treatment of the Journey is unsettled **on purpose**. It is the part of the site the owner cares most about, and prose is the wrong medium for deciding it. It was built with defaults — era chapters, date ranges, work entries visually distinguished — and is settled by reacting to a real screen. Expect revision here; it is planned for, not a risk.

**The placeholders are gone.** The owner's real photographs and captions landed on
2026-08-20, replacing every grey box, along with the page-top note that described the
chapters as provisional. The shape is therefore no longer *blocked on content* — it can now
be judged on a real screen with real pictures in it, which is exactly the reaction this
section was waiting for. It remains open: what changes next is a reaction to what is there,
not a guess at what might be.

Three owner-scoped edits already made to the preview are waiting on that reaction, and none is an oversight to correct: the Bizybear entry was removed from the Journey and, later, from the Work tab too (decision 43); the CMU Sophomore era was removed entirely, which drops 996 Ventures from the Journey while keeping it on the Work tab (decision 31, the same pattern as Bizybear); and the Summer 2026 era was merged from three entries into one, which necessarily costs that era the work/personal type distinction — an entry cannot be both.

### 11.2 Content required from owner
Supplied 2026-08-19 and now living in the hand-written pages at the repository root: work
experience, the curated projects, the three social accounts (GitHub, LinkedIn, email), and
`headshot.jpg`. It is real content, not placeholder copy, and under decision 58 it stays
where it is — there is no framework build waiting to port it into MDX. The company logos in
`logos/` (decision 41) and the three project screenshots in `projects/` (decision 45) are
owner-supplied on the same terms: each one comes from a source the owner confirmed, and an
entry whose source has not been confirmed carries no mark and no screenshot rather than a
substitute. Where a screenshot shows what could be read as personal data, the owner confirms
its provenance before it ships, because a public repository cannot unpublish a file from its
own history: the patient names in `projects/patientscope-ai.png` are confirmed synthetic
(decision 55).

**Closed 2026-08-21 by decision 39.** The awards open item is retired with the section
that held it: the one confirmed award is a sentence inside the ManuAI project entry, and
there is no longer a section standing empty-handed waiting for a second. A further award
is an owner decision about where it goes, not a slot already cut for it.

### 11.3 Domain
**Closed 2026-08-20.** `jonathangong.com` is registered, connected, and serving the site.
See §7.5.

## 12. Success criteria

1. A recruiter can state Jonathan's background, best work, and how to contact him within thirty seconds of landing.
2. He can publish a blog post from a browser without opening an editor or touching git.
3. He can add a Journey entry with twenty photos in a single sitting.
4. Adding a year of content requires no infrastructure decision, no bill, and no migration.
5. The site does not look like a template.

## 13. Decision log

| # | Decision | Rationale |
|---|---|---|
| 1 | Recruiter-first, personal depth as differentiator | Competing in the CMU pipeline; the human layer is the edge |
| 2 | Front door / deep room structure | Journey-led buries the professional material; co-equal nav flattens emphasis |
| 3 | ~~Blog real but occasional; one post at launch~~ **SUPERSEDED by 34** | Zero posts reads as abandoned. That reasoning is overruled, not reinterpreted: the site is live with an empty blog and the owner accepts how it reads. The blog stays real and occasional under 34; only the at-launch post is retired |
| 4 | Admin UI for content | Owner override of a files-only recommendation |
| 5 | Name: Jonathan Gong; domain deferred | Deferral closed 2026-08-20: `jonathangong.com` is registered and serving the site (§7.5, decision 32) |
| 6 | True clean slate; old `portfolio` repo ignored entirely | Owner's decision |
| 7 | Git-backed content, no database | ~6 posts/year does not justify permanent database operation; git gives history, backup, rollback, portability free |
| 8 | Admin scope: content only | Work/projects/awards change rarely; a CRUD interface for five fields costs more than editing a file |
| 9 | Journey grouped by era | Owner's choice over flat stream and expandable spine |
| 10 | Journey noindexed; no per-entry privacy | Owner's choice; consequence accepted in §8 |
| 11 | ~~Substantive work entries (2–3 lines, metrics)~~ **SUPERSEDED by 35** | Terse listings tell a recruiter nothing. That reasoning is overruled, not reinterpreted: both the bullet structure and the numbers are gone |
| 12 | Projects hand-curated | Public repos include scratch work; auto-sync weakens the page |
| 13 | Editorial-warm visual direction | Photographs need editorial minimalism, not utilitarian minimalism |
| 14 | Images in repo | Blob exhausted; removes every external quota and dependency |
| 15 | ~~Next.js App Router + MDX + Tailwind~~ **SUPERSEDED by 58** | Admin is a real app; existing familiarity; one deployment. That reasoning is overruled, not reinterpreted: the owner kept the hand-written static pages and the admin was built on them with no framework, no build step, and no `package.json` |
| 16 | GitHub OAuth, single account | Same identity that owns the repo; no stored credential |
| 17 | *(open — Journey shape, §11.1)* | Settled visually, not in prose |
| 18 | ~~Awards → own section~~ **SUPERSEDED by 39**; no PDF; headshot yes; GPS stripped always | Owner's decisions except GPS, which is non-negotiable. The original "3–4 awards" figure was the owner's recollection; the résumés contain exactly one, and the section built to hold more is gone under 39 — the award now sits in the project it was won with. The rest of the row stands |
| 19 | Ship fast, full structure | See §10, now two drops (decision 32) |
| 20 | ~~Single deployment including admin~~ **SUPERSEDED by 32** | Owner override of a two-drop recommendation. Overtaken by events: the public site went live on its own domain before the admin existed, which §10 had already flagged as the condition for reverting to two drops |
| 21 | Real content, projects seeded from repos | Owner's choice over placeholders |
| 22 | Three visual directions | Taste is comparative |
| 23 | Journey and blog in nav from day one | Structure visible; the blog ships empty (decision 34) |
| 24 | Considered motion | Near-static undersells a photo timeline; showcase-tier reads as a template |
| 25 | `/projects` own page; About on front door | Owner's decision; About would compete with the Journey |
| 26 | ~~Light default, dark opt-in~~ **SUPERSEDED by 27** | Owner's decision, 2026-08-19. A portfolio should look the way its author intended on first load; dark stays available as an opt-in |
| 27 | **Plain / white / empty, tabbed front door.** Supersedes 2, 13, 24, 25, 26 | Owner reviewed three directions on 2026-08-19 and rejected all three as too cluttered and too fancy. Requested a simplistic layout, plain typography, heavy negative space, pure white, and one section per tab instead of a stacked scroll. The reference is davidchung.io, not juliannth.com |
| 28 | Social links as icons; headshot large and circular, head-framed | Owner's instruction 2026-08-19, reviewing plain-v1. Narrow, explicit exceptions to decision 27's no-icons / no-photo-treatment rules; everything else in 27 stands |
| 29 | Social icons near-black (`#111111`); link accent unchanged | Owner's instruction 2026-08-19, reviewing plain-v2: "the social icon should be black." Scoped to the icons — body links stay accent-coloured and underlined, because links that look like text are a usability regression |
| 30 | Work entries may link the company name, for confirmed companies only | Owner's instruction 2026-08-19. ScottyLabs and 996 Ventures are confirmed and linked; the remaining companies stay plain text until the owner confirms a URL, because a guessed domain is worse than no link. Styled as an ordinary body link — no icon, no external-link marker, no new colour |
| 31 | CMU Sophomore era removed from the Journey | Owner's instruction 2026-08-20. Drops 996 Ventures and "Back on campus" from the timeline; 996 Ventures stays on the front door's Work tab, the same pattern as the earlier removal of Bizybear from the Journey (§11.1; Bizybear later left the Work tab as well, decision 43). The Journey is a curated set of chapters, not a complete record |
| 32 | **Public site live before the admin exists.** Supersedes 20 | Captain's instruction 2026-08-20. `jonathangong.com` is registered, connected, and serving the static preview in production. §10 had carried the single-deployment rule as an assumption flagged for overrule; this is that overrule, so §10 is now two drops and the admin (stage 3) ships separately |
| 33 | Committed images must carry no embedded metadata, enforced in CI | Two photos in the first real Journey batch arrived carrying GPS that resolved to real locations, and this repository is public — an unstripped commit publishes them permanently in git history. §7.3 and §8 already required stripping; `check-design-rules.py` now makes it structural rather than dependent on whoever adds the next photo. Parsed at the JPEG-segment / PNG-chunk level, because the bytes `Exif` and `GPS` occur naturally inside compressed scan data and a substring search flags clean files |
| 34 | **Blog ships empty; posts are occasional, added when written.** Supersedes 3 | Captain's instruction 2026-08-20, retiring the requirement that the site launch with one real post. Decision 3's "zero posts reads as abandoned" rationale is overruled outright: the public site is live at `jonathangong.com` with no posts and that is the accepted state. §5.3 and stage 4 of §10 follow; row 23's "blog seeded with one real post" clause is retired with it |
| 35 | **Work and project entries are brief prose with no metrics.** Supersedes 11 | Owner's explicit instruction 2026-08-20, against firstmate's recommendation to keep the figures. Every three-bullet `entry-body` list in Work and Projects became one to two sentences, and the numeric performance figures were removed outright — signup counts, ambassador and user counts, bug and turnaround reductions, launch and iteration counts, analytics and simulation counts, and the "200+ competitors" figure inside the ManuAI project entry. Nothing was invented to replace them and short entries stay short. Scoped to Work and Projects: ~~the Awards panel keeps "1st Place" and "200+ competitors"~~ **SUPERSEDED by 39**, and `entry-meta` lines are unaffected. §5.1 and §5.2 are rewritten to match |
| 36 | **The measure widens from 720px to 880px.** Narrowly overrides §9 for this token only | Owner's instruction 2026-08-20: "a little bit more, not too much". 720px gave roughly 70 characters at 17px and left the front door feeling narrow; 880px is about 88 characters and still leaves roughly 280px of margin each side at 1440px. Hard cap 900px — the About paragraph is the readability constraint, and past it the line grows harder to track back. A single `--measure` token, not a second prose-vs-entry measure. §9's "Do not fill space" is set aside for this one token and nothing else: the negative-space principle otherwise stands in full |
| 37 | **`zero-external-requests` narrows from "no `<link>` at all" to "no `<link>` that fetches off-site".** Amends decision 33's checker, one day on | The rule shipped 2026-08-20 rejecting every `<link>` element with "the page must fetch nothing", which overshot its own intent: the same function already permitted same-origin `src` and only failed off-site ones, and `<link rel="canonical">` starts no fetch whatsoever. Blanket rejection would have blocked a canonical tag and a favicon link — both of which fetch nothing the browser would not already request from the root convention paths. The rule now turns on what the tag makes the browser do: any stylesheet link and any off-site href still fail; same-origin `canonical`, `icon`, and `apple-touch-icon` pass, and every other `rel` (`preconnect`, `preload`, `prefetch`, a bare `<link>` with no `rel`) still fails. This is a deliberate narrowing to the rule's stated purpose, not the constraint eroding: zero external requests is unchanged and still enforced, and `.github/scripts/test-design-rules.py` pins both halves — what must still fail and what must now pass — so a future permissive edit fails CI instead of shipping |
| 38 | The site carries a favicon, per-page metadata, `robots.txt`, and `sitemap.xml` | Owner's instruction 2026-08-21. The live site returned 404 for `/favicon.ico`, `/robots.txt`, and `/sitemap.xml`, and its `<head>` held only charset, viewport, and title, so search results and social previews had nothing to work with. The icons are derived from `headshot.jpg`, cropped tighter to the face because a head-and-shoulders photo turns to mush at 16px, and land at the root convention paths so they work with or without a `<link>` tag. Descriptions are per page and distinct. `journey.html` is excluded from the promotion — it keeps its `noindex`, gets no canonical, no Open Graph, and no structured data, and is left out of the sitemap (§8). It is deliberately **not** `Disallow`ed in `robots.txt`: a disallowed page is never crawled, so its `noindex` is never read and the bare URL can still be indexed from inbound links, which would make the exclusion weaker rather than stronger. Canonical URLs name the apex because apex and `www` both serve 200 (§7.5). `sameAs` lists only the GitHub and LinkedIn URLs already confirmed in `ALLOWED_LINK_PREFIXES`; decision 30's no-guessed-URLs rule applies to structured data too. No visible pixel changes except the browser tab icon. §7.6 carries this contract forward as a standing requirement of the site; decision 58 dropped the Next.js build this row expected to inherit it, and §7.6 was rewritten around the two mechanisms that replaced it |
| 39 | **Awards section removed; the one award lives in the ManuAI project entry.** Supersedes 18 | Owner's instruction 2026-08-21. The award is only legible next to the thing that won it, and a tab holding a single entry advertised its own thinness. The ManuAI entry already carried the sentence, so this was a deletion, not a migration: the `#awards` tab, its panel, and its entry in the front door's `TABS` array are gone from `index.html`, and the dangling `Awards` link is gone from the `journey.html` and `blog.html` mastheads. "200+ competitors" dies with the Awards panel and is not relocated — decision 35 had already removed the other numeric claims there. The About paragraph keeps its own narrative phrasing of the same result, deliberately: decision 35 never scoped About. §3, §4, §5.2, the removed Awards section (Blog and Journey renumbered to §5.3/§5.4) and §11.2 follow; a stale `#awards` bookmark falls back to About, which is the routing that was already there |
| 40 | Corgi and Scurry confirmed as linkable companies | Owner's confirmation 2026-08-21, logged as decision 30 requires. `https://www.corgi.insure/` and `https://scurryconsulting.com/`, both reachable at the time of confirmation and added to `ALLOWED_LINK_PREFIXES` exactly as given — Corgi's host carries `www.` and Scurry's does not, and neither was normalised into the other's shape. The company name is linked, not the role, matching 996 Ventures and ScottyLabs. Bizybear stayed plain text while it was on the page: no URL was ever confirmed for it, and decision 30 makes an unlinked name the correct outcome rather than a gap to fill. The entry itself was removed by decision 43 |
| 41 | **Work-entry company logos are full colour, overriding §9's "no badges" and palette limit for those marks only** | Owner's instruction 2026-08-21. Firstmate escalated the conflict with §9 and recommended monochrome marks matching the `#111111` social icons; the owner reviewed that conflict and chose full colour, so this row records the override the same way decision 36 records the measure's. Four of the five entries then on the page carry a mark — 996 Ventures, Corgi, ScottyLabs, and Scurry, each from a source the owner confirmed and each committed to `logos/` and referenced relatively, because zero external requests is not relaxed and a company's asset is never hotlinked. **Bizybear carried none**: no logo URL was ever confirmed for it, decision 30 forbids guessing one, and the owner approved the empty slot — no placeholder, initial, or generic glyph stands in for it. That entry was removed by decision 43, so the empty slot is no longer on the page, but the rule it demonstrated still binds the next unconfirmed mark. The marks are used unaltered, which is what keeps nominative use of an employer's logo on a personal CV site straightforward; the only file-level changes are removing empty transparent canvas from the 996 Ventures wordmark (a 637x364 mark centred in a 1024x1024 file, which a plain resize would have rendered as 7px glyphs) and correcting Scurry's SVG root `width`/`height` from a square `64x64` to its own `13:10` viewBox ratio, so it stops rendering letterboxed. Neither touches the drawing. The `.entry-logo` rule fitted every mark to a 20px band inside the title's 27.19px line box, so the vertical rhythm and the 880px measure were unchanged — **superseded by 44**, which doubles the band to 40px and moves the mark out of the line box into a real grid column; and ~~width runs free to 36px so no mark is distorted~~ **CORRECTED by 42**, which replaces the free width with the shared fixed-width slot and keeps each mark undistorted inside it with `object-fit: contain`. Each mark carries `alt=""`: the company name sits in the title as text immediately after it, so a described logo would make a screen reader announce every company twice. The mark sits **outside** the `<a>` on the four linked names, keeping the click target on the text. `check-design-rules.py` needed no change — no rule fired on the logos, so none was narrowed |
| 42 | Work-entry logos sit in a shared fixed-width slot, so all the company names keep one left edge | Firstmate's visual review of the preview, 2026-08-21. Decision 41 shipped with `width: auto` on the mark, so each logo set its own width and pushed its company name to a different x — 387/372/372/378 across the four marked entries, with Bizybear falling back to the panel edge at 344. A 43px ragged edge in a five-item list (the panel held five entries until decision 43), on a page whose stated design is negative space and restraint, read as broken rather than deliberate. The layout the owner approved showed the names sharing one left edge with Bizybear's slot simply empty: a gap where a logo would be, not a line starting further left than every other line. The slot is reserved on the Work `.entry-title` as `padding-left: 43px` — the widest mark (996 Ventures at 35px) plus the existing 8px gap, so nothing narrowed — and the mark is pulled back into that gutter with a matching negative margin. `object-fit: contain` with `object-position: left center` keeps each mark's own aspect ratio inside the slot, left-aligned; no logo is stretched, cropped, or letterboxed, and no image file changed. Scoped to `[data-panel="work"]` because the Projects panel shares `.entry-title` and must not gain a gutter (verified: Projects titles keep `padding-left: 0` at x=344). This corrects decision 41's implementation; it does not reopen any of its decisions — full colour, the four-of-five coverage, and Bizybear's empty slot all stood at the time, and full colour still does. The slot mechanism itself is unchanged by decision 44, which only widens it from 43px to 40px-plus-gap and reserves it on a grid column instead of the title's padding |
| 43 | **Bizybear removed from the Work panel.** The company no longer appears anywhere on the site | Owner's instruction 2026-08-24. The Journey dropped the entry earlier (§11.1); this removes the remaining one, on the front door's Work tab, so the four entries left are 996 Ventures, Corgi, ScottyLabs, and Scurry. Not an oversight to correct back: the Work tab is a curated list, the same way the Journey is a curated set of chapters. The prose the removal falsified was corrected in the same pass rather than left standing — decision 40's "Bizybear stays plain text", decision 41's four-of-five coverage and empty slot, decision 42's "five company names", §11.1's account of which tab kept the entry, and `AGENTS.md`'s use of Bizybear as the worked example of an unconfirmed logo source. The **rule** that example carried is untouched and still binds: a company whose logo source the owner has not confirmed carries no mark, and no placeholder, initial, or generic glyph stands in for it (decision 30). So is decision 42's shared-slot contract — every remaining entry happens to carry a mark, but the reserved column stays, because an unmarked entry must still hold the same indent |
| 44 | **Work-entry logos enlarged to a 40px band, superseding the 20px sizing in decisions 41 and 42** | Owner's instruction 2026-08-24. The marks read as title ornament at 20px; the owner asked for them noticeably larger, and 40px is roughly double. Every mark is fitted to a 40px square with `object-fit: contain`, so each keeps its own aspect ratio and its **long edge** lands at 40px — the three square-ish marks double, and the 996 Ventures wordmark, already width-constrained at 35px, grows to 40x23. A wide wordmark reading smaller than a square mark at the same long edge is the honest cost of not distorting it, not a defect. At 40px a mark no longer fits the title's 27.19px line box, so decision 41's inline image with a `vertical-align` nudge is replaced by a two-column grid on `[data-panel="work"] .entry` — a fixed `40px` column, a `16px` gap, and the mark spanning the title and meta rows, vertically centred against that block. The `<img>` therefore moves out of `.entry-title` and becomes a direct child of the entry; it stays outside the `<a>`, keeps `alt=""`, and its intrinsic `width`/`height` attributes are unchanged. The grid stays scoped to `[data-panel="work"]` so the Projects panel, which shares `.entry` and `.entry-title`, gains no column (verified: Projects titles hold x=264, the panel edge). **Nothing else about decision 41 moves** — the marks are still full colour, still unaltered, and still have nothing drawn around them: no card, border, shadow, panel, or background. Decision 42's shared-left-edge contract is met by the grid column instead of the title's `padding-left`. No image file changed: 996 Ventures at 70px and ScottyLabs at 37px still cover a 40px display box at ~1.75x and ~0.93x, close enough that no re-export was warranted, and ScottyLabs has no confirmed source on hand to re-export from anyway — decision 30's no-guessing rule covers logo sources, so re-fetching one from the web was not an option. Checked at 1280px and at the 560px breakpoint: 40px plus a 16px gap leaves the title uncrowded at 375px, so the breakpoint needed no override. Decision 36's 880px `--measure` token is unchanged — it was set for the About paragraph's readability, which the Work body was never the constraint on — but the 40px column and its 16px gap sit inside that measure, so the Work panel's effective body measure is 824px, and the entry's title, meta, and body now share one left edge rather than the body starting flush at the panel edge. Firstmate raised that indent as a side effect on 2026-08-24 and the owner reviewed it the same day and kept it, so it is the intended layout, not a consequence to undo. The Projects panel is untouched at 880px |
| 45 | **Projects entries become image cards, overriding §9's "no cards" and "no borders-as-styling" for that panel only** | Owner's instruction 2026-08-25. Firstmate raised the conflict with §9 explicitly before anything was built — the section prohibits cards and borders-as-styling in the same breath — and the owner chose cards anyway, so this row records the override the way decision 41 records the full-colour logos' and decision 36 the measure's. It is not an oversight to correct back. **What it grants:** a `1px` hairline border in a light neutral (`--rule`, `#dcdcdc`) around a Projects entry, and one committed screenshot filling that card. **What it does not grant:** anything to any other panel, and inside the card no shadow, no gradient, no coloured or tinted panel. The three images are committed to `projects/`, referenced relatively, and stripped of embedded metadata like every other image (decision 33); they share one aspect ratio and one pixel size (1080x450, 12:5) so the cards read as the same kind of object, and each was cropped to that ratio rather than letterboxed or stretched. Each `<img>` carries a real `alt` and explicit `width`/`height`, the opposite of the Work logos' `alt=""` (decision 41) because here the image says something the prose does not. A linked card is the click target through an empty `::after` stretched from the title's `<a>`, which keeps the visible link on the title text (decision 29) instead of flattening the prose into link colour; `.entry-links` is positioned above that overlay so PatientScope's `Repository` link stays independently clickable. Every rule is scoped to `[data-panel="projects"]`, the mirror of decision 44's scoping — verified after the change that the Work panel renders pixel-for-pixel identically, and that Work entries still carry no border, no positioning, and their 40px logo column. **Amended the same day by the owner's redirect, decisions 48–52:** ~~the title, meta, and body sit beneath the image on the resting card~~ they are revealed on hover instead (48); ~~no `border-radius`, the headshot is still the only shaped element~~ the card is rounded and is now the second (49); ~~a responsive grid, three across at the 880px measure~~ one card per row (51). Two clauses of this row survive that redirect unchanged and are restated by decision 52: **no motion** — no transition, no hover animation, no transform — and nothing else drawn inside the card |
| 46 | **Poker Bot and the C0 Virtual Machine removed from Projects.** The panel is three entries | Owner's instruction 2026-08-25. Projects is a curated list, the same way the Work tab is (decision 43) and the Journey is a curated set of chapters (decision 31): the removal is the decision, not a gap to fill, and neither entry returns because a later session notices the repository still exists. ManuAI, PatientScope AI, and Chalk remain, in that order. §5.2 follows — the "five projects carried by the root static preview" set is retired with them |
| 47 | ManuAI and PatientScope AI linked to confirmed destinations; **Chalk deliberately left unlinked** | Owner's confirmation 2026-08-25, logged as decision 30 requires. `https://www.youtube.com/watch?v=9Mp3-vZTWuM` for ManuAI and `https://devpost.com/software/patientscope-ai` for PatientScope AI, both verified reachable (HTTP 200, no redirect) at the time of confirmation and added to `ALLOWED_LINK_PREFIXES` exactly as given — the YouTube host carries `www.` and the Devpost host does not, and neither was normalised into the other's shape, the same care decision 40 took with Corgi and Scurry. PatientScope AI keeps its existing `Repository` link in `.entry-links`; the card link is in addition to it, not a replacement. **The owner declined to link Chalk.** No URL was confirmed for it, so it carries none: decision 30 makes an unlinked entry the correct outcome, and a future session should read the missing link as the decision it is rather than infer one from the project's screenshot or find one on the web. Its card carries no anchor at all, so nothing in it takes a pointer cursor or implies a click. **Amended by decision 48:** it is not otherwise inert — ~~no hover state~~ its overlay opens on hover and focus exactly like the other two, because a project the visitor cannot click is still a project they must be able to read. Having no focusable descendant, it takes `tabindex="0"` so a keyboard user reaches it; that attribute exists for the reveal, not to imply a destination |
| 48 | **A Projects card shows the image alone; the title and description are revealed on hover, on focus, and shown permanently on small screens** | Owner's redirect 2026-08-25, superseding decision 45's resting layout: "can we instead have it so all the cards just show the image and they're rounded and more aesthetic? When you hover over the card you see the description." So the card *is* the screenshot at rest, and the title, `entry-meta` line, one-sentence description, and any `.entry-links` row sit in an overlay over a **flat** translucent white scrim — flat because §9 and CI both reject a gradient, and white because it keeps the site's own colour language (near-black text, grey meta, the link accent) rather than introducing white-on-dark. The scrim is `rgba(255, 255, 255, 0.94)`, chosen so the composite is effectively white under *any* screenshot: the images run from ManuAI's dark camera feed to PatientScope's white dashboard, and at that alpha the worst case a black pixel can produce is `rgb(240, 240, 240)`, which holds the body text at 16.6:1, the grey meta at 4.7:1, and the link accent above 8:1. Contrast therefore does not depend on which image the text lands over, which is the failure mode a lighter scrim would have had. **Three access paths are part of the decision, not polish on top of it**, because hover-only content is unreachable for most of the ways people use a site: `:focus-within` opens the overlay for a keyboard user (Chalk, having no link and so no focusable descendant, takes `tabindex="0"` to earn a tab stop); ~~at the 560px breakpoint and below the overlay stops being an overlay and lays out permanently beneath the image, unscrimmed, with no tap-to-reveal hack, because phones do not hover~~ **SUPERSEDED by 53**, which keeps the permanent unscrimmed layout and the no-tap-to-reveal rule exactly as written but gates it on hover and pointer *capability* plus a measured `min-width` floor rather than on the 560px breakpoint — the width test left an iPad with neither the overlay nor the permanent text, and left a 561-660px hovering window clipping the title off the top of the card; and the text is real markup in the DOM at all times, hidden only by `opacity` — never `display: none`, `visibility: hidden`, `aria-hidden`, CSS `content`, or script — so a screen reader reads all three descriptions with no interaction at all. That makes the Projects panel the first part of this site to carry a genuine interactive state: **its visually hidden text is live markup, not leftovers, and a future session must not read it as dead and delete it.** Verified at 1280px that all three overlays open and stay legible over their own screenshot, that every tab stop opens its card and shows a focus ring, and at 560px and 375px that nothing depends on hover |
| 49 | **Projects cards are rounded, overriding §9's single-radius rule; the CI gate widens from one selector to two** | Owner's redirect 2026-08-25 ("rounded and more aesthetic"). The headshot had been the only element on the site permitted a non-zero `border-radius` since decision 28, and decision 45 had explicitly kept it that way a few hours earlier; this overrides that. The card takes `border-radius: 10px` plus `overflow: hidden`, which is what makes the radius clip the screenshot so no square image corner pokes out past it. **The headshot is no longer the only rounded element on the site, and that is now a two-item list rather than a principle** — it grants nothing to any other component, and a radius anywhere else is still a defect. `check-design-rules.py`'s `no-decoration` rule was widened the narrow way, by selector: a `RADIUS_EXEMPT_SELECTORS` set naming `.masthead img` and `[data-panel="projects"] .entry` and nothing else. The check also tightened while it moved — it now matches the whole selector, comma part by comma part, where it used to test for `.masthead img` as a substring, because `[data-panel="projects"] .entry-title` shares a prefix with the card and must not inherit the permission, and `.masthead img, .anything-else` must not launder a radius onto the second half. Nothing else in that rule moved: the `transition`, `@keyframes`, `animation`, gradient, and shadow branches are untouched. `.github/scripts/test-design-rules.py` gained twelve cases pinning both halves of the new boundary — both exempt selectors pass, a zero radius passes anywhere, and `.entry`, `[data-panel="work"] .entry`, the shared-prefix selectors, and a mixed comma group all still fail — for the same reason decision 37 pinned the `<link>` rule: a widening that quietly permitted a radius everywhere would still pass CI, and that test file exists to catch exactly that |
| 50 | **Projects descriptions condensed to one sentence each** | Owner's redirect 2026-08-25 — "if any of them are longer than a couple of sentences, then squish them down into just one sentence" — applied to all three, which were each two sentences of 30 to 40 words and too long for any overlay to carry. Condensing was cutting, not rewriting: no capability, metric, or claim appears that the longer prose did not already carry. What was deliberately kept through the cut: **ManuAI's 1st place at the Y Combinator × Moss Conversational AI Hackathon**, which is the strongest credential on the page and which the About paragraph already refers to, so dropping it would have left that reference dangling (decision 39 put the award in this entry for the same reason); PatientScope AI as ICU clinical decision support built on MIMIC-IV; and Chalk as an AI voice tutor that draws synced whiteboard animations. What went: ManuAI's hackathon sponsor, PatientScope's CTE and split-hosting sentence, and Chalk's JSON-format and renderer sentence. The `.entry-meta` date-and-stack line is unchanged — it was already short — and moves into the overlay with the title. Decision 35's "short entries stay short and nothing is invented to replace them" governs this the same way it governed the original cut |
| 51 | **Projects cards lay out one per row at full measure**, closing the grid-width question | Owner's decision 2026-08-25, settling a question firstmate had raised and paused on. Three across put each image at about **234x97**, which is unreadable and defeats the point of having images at all; one per row gives roughly **752x313**. The panel's 24px rhythm between cards is unchanged, and the grid is now a single `1fr` column at every width rather than an `auto-fit` track — which also retires the two-column middle range decision 45 shipped. The 560px breakpoint no longer needs a column override, because one column is the layout everywhere; ~~what it overrides now is the reveal (decision 48)~~ **SUPERSEDED by 53** — the reveal moved off that breakpoint onto a capability query, so the 560px block now carries nothing about Projects at all. Checked for horizontal overflow at 1280px, 560px, and 375px: none |
| 52 | **Motion stayed at zero through the hover redirect; §9's motion rule and CI's `transition` ban were not relaxed** | Recorded because the opposite is the obvious thing for a future session to assume. A hover reveal is the classic reason to reach for an ease, and both §9 ("motion is near-zero") and `check-design-rules.py`'s `no-decoration` rule (which rejects any `transition:` outright) were left exactly as they were. The reveal is an `opacity` switch with no transition, no fade, no transform, and no `@keyframes` — measured in the browser as `transition-duration: 0s` on the overlay. This is deliberate and is not a thing to improve: if the design is ever judged to fail without easing, that is an owner decision to reopen, not an implementation gap to close. `test-design-rules.py` now pins it directly, asserting that a `transition` and a gradient scrim on the overlay's own selector both still fail |
| 53 | **The Projects reveal is gated on hover and pointer capability plus a measured width floor, not on the viewport breakpoint.** Supersedes the small-screen clause of 48 | Owner's decision 2026-08-25, after firstmate escalated two findings that the width-based rule could not close. **First**, a touch device wider than 560px had neither hover nor the permanent layout: an iPad at 768px portrait or 1024px landscape rendered the panel as three unlabelled screenshots, and a tap on ManuAI or PatientScope left the site with nothing on screen naming the destination, while Chalk — `tabindex="0"` and not a link — behaved differently again depending on Safari's hover emulation. **Second**, and separately, a *hovering* window in the 561-660px band clipped the overlay's title off the top: the card's height is locked to the image's 12:5 ratio while the overlay's text grows as the card narrows, so `justify-content: flex-end` pushed the excess past the top edge, where `overflow: hidden` cut it away. Decision 48's verification pass at 1280px, 560px and 375px had bracketed that band without entering it. Measured title-top offsets against the card's top edge, negative meaning clipped away entirely (ManuAI / PatientScope / Chalk): **561px** -53 / -85 / -49; **600px** -36 / -69 / -9; **640px** +8 / -28 / +35; **700px** +33 / +24 / +60; **720px** +41 / +32 / +68; **768px** +88 / +52 / +88. PatientScope's overlay is the tallest — longest description plus the Repository row — and only clears the overlay's own 28px top padding from 720px up. The fix inverts the structure so that **the accessible layout is the default and the overlay is the capability-gated enhancement**: `.entry-reveal` is static, opaque, unscrimmed and padded by default, and only inside `@media (hover: hover) and (pointer: fine) and (min-width: 768px)` does it become the absolute, scrimmed, `opacity: 0` overlay with its `:hover` and `:focus-within` rules. 768px is the first round value above the 720px measured floor and also keeps an iPad-width window on the permanent layout; **do not lower it without re-measuring PatientScope**. The now-redundant `max-width: 560px` override is deleted, because the permanent layout is the default at every width. Nothing else moved: the 12:5 ratio, the 1080x450 files, one card per row, the 24px gap, the radius, the border and the `rgba(255, 255, 255, 0.94)` scrim are unchanged, **motion is still zero** (decision 52 — no transition, transform or animation was added and CI's ban was not relaxed), no JavaScript was introduced, the hidden text is still hidden by `opacity` alone, Chalk keeps its `tabindex="0"`, and every rule stays scoped to `[data-panel="projects"]`. Re-verified: the capability gate evaluates false and the text is permanently visible on emulated iPad 768x1024 and 1024x768 touch profiles and on a 375x812 phone; no title or body clips at 560, 600, 640 or 767px on a hovering pointer, nor at any width from 768px up (worst case is PatientScope at +52 against 28px of padding at the floor itself); hover opens all three overlays at 1280px with `transition-duration: 0s`; the four keyboard tab stops still each open their card's reveal with a focus ring; whole-card hit-testing still resolves ManuAI and PatientScope to their URLs at top, middle and bottom with `cursor: pointer` while Chalk returns `cursor: auto`, and PatientScope's Repository link stays independently clickable. The Work and About panels, `journey.html` and `blog.html` were pixel-diffed against the pre-fix commit at 1280, 768, 560 and 375px: identical. §5.2's Touch bullet, §9's Projects exception and `AGENTS.md` all now state the capability rule |
| 54 | **The three Projects screenshots carry `loading="lazy"`** | Firstmate's finding, owner's decision 2026-08-25. The images total 762KB — `manuai.png` 369KB, `chalk.png` 257KB, `patientscope-ai.png` 136KB — against a previous whole-page weight of a headshot at 36KB, and every one of them was fetched on **every** load of `/` even though About is the default panel and Projects is `display: none` until its tab is opened: `display: none` does not stop an `<img src>` from loading. An element with no box never intersects the viewport, so `loading="lazy"` defers all three until the panel is actually shown, and a visitor who never opens Projects never pays for them. Verified: zero `projects/` requests on load of `/`, all three requested on opening the tab. **Re-exporting or re-encoding the images was considered and rejected** — the owner is explicit that the stripped-and-cropped PNGs ship byte-for-byte as committed (decisions 45 and 48), so converting them to JPEG, or re-exporting at the 1504x627 that would match the display size at 2x, was not done. The existing `width`/`height` attributes are kept so nothing reflows as a deferred image arrives |
| 55 | **The patient names in `projects/patientscope-ai.png` are owner-confirmed synthetic placeholders** | Owner's confirmation 2026-08-25, logged the way decision 30 requires an owner confirmation to be logged, and obtained **before** the file shipped rather than after — a public repository cannot unpublish an image from its own git history, which is why the question was asked up front. Firstmate flagged that the screenshot puts patient-level rows on a live public site: full names ("Christopher White", "Charles Hernandez", "Matthew Garcia") beside lab values and timestamps. The owner confirms they are **app-generated surrogates, not real people**, which is consistent with the underlying data — MIMIC-IV carries no patient names at all, and the far-future dates in the frame (11/17/2201, 5/23/2187, 10/27/2181) are MIMIC-IV's date-shifting signature. The file therefore ships exactly as committed: it is **not** to be re-cropped, blurred, re-exported, or replaced, and a future session must not read those names as a privacy defect to correct. This row records a positive confirmation, not an unreviewed oversight, and it **loosens nothing**: §7.3, §8 and decision 33's rule against publishing identifying data into this repository stand unchanged, and the next screenshot carrying anything that looks like personal data needs its own confirmation on the same terms |
| 56 | **The About paragraph is replaced by four short paragraphs of the owner's own copy, and no longer narrates the hackathon result** | Owner's instruction 2026-08-31, supplying the replacement text himself. The single About paragraph — which opened "Hi, I'm Jonathan" and closed "my inbox is open" — is gone, along with the `.note` education line beneath it ("Carnegie Mellon University — B.S. Information Systems, double major in Artificial Intelligence. August 2025 – May 2029."); the `.note` CSS rule stays, because `blog.html` still uses it and the three inline stylesheets are required to stay byte-identical. The new copy is the owner's words about himself and is not to be rewritten, expanded, or condensed by a future session. **This narrows two standing rows.** Decision 39 says "The About paragraph keeps its own narrative phrasing of the same result, deliberately" and decision 50 says the ManuAI award was kept through the one-sentence cut partly because "the About paragraph already refers to" it — both are now false as to About, and a reader following either row will look for a sentence that is gone. **The award's home in the front-door panels is the ManuAI project entry alone** — `journey.html` narrates the same win separately, in its Summer 2026 era — on the owner's instruction, and that entry keeps it: the credential did not leave the site, and this was accepted rather than overlooked. Neither earlier row is rewritten in place; they are superseded here, the way this log supersedes elsewhere. **One deliberate departure from the supplied text:** the owner wrote "inquires" and it ships as "inquiries" — a spelling correction to an obvious typo on a professional portfolio page, made knowingly and reported to the owner, recorded so it is not later read as drift and reverted. Everything else is verbatim, including the fragment "A little bit about me.", the unhyphenated "go to market", and the closing exclamation mark. "reach out" in the last paragraph is a `mailto:jagong@andrew.cmu.edu` link — the same address the masthead email icon already uses, so no new destination and no `ALLOWED_LINK_PREFIXES` change — carrying no class, inline style, `target`, or `rel`, so it inherits the page's existing link styling. **No `<head>` metadata changed:** the `description`, Open Graph, Twitter, and JSON-LD strings on `index.html` and `blog.html` still say "Information Systems and Artificial Intelligence student at Carnegie Mellon" and the JSON-LD keeps its `alumniOf` entry — the AI double major is still true, merely no longer in the prose, and the owner asked for a copy rewrite rather than a claims audit. The masthead one-liner is untouched on all three pages. No CSS, markup pattern, or JavaScript changed; decision 36's 880px `--measure` still governs the panel, and no horizontal overflow or layout change was found at 1280, 768, 560 or 375px |
| 57 | **About's four paragraphs are separated by 24px, a scoped exception to the panel's 56px rhythm** | Firstmate's finding on decision 56, owner's decision 2026-08-31 taken after reviewing 56px, 24px and 16px rendered. `.panel > * + *` was sized as the **between-entry** rhythm — it separates whole Work entries, and before decision 56 it separated the single About paragraph from the grey `.note` line — and four short prose paragraphs inherited it — three of one line each, and a third that wraps to three lines at the 880px measure — so the bio read as four disconnected blocks rather than one continuous introduction on the site's default landing view: **the paragraphs spanned 331px, being 163px of text over six lines and 168px of empty gap**. 16px was rejected in the other direction, because the gap between paragraphs would fall below the paragraph's own roughly 27px line spacing and a paragraph break would read as weaker than a line break inside one. The whole change is one rule, `[data-panel="about"] > p + p { margin-top: 24px; }`, **scoped to About so no other panel moves**: `.panel > * + * { margin-top: 56px; }` is unchanged and still governs Work, Projects and every other panel child (verified: Work, Projects, `journey.html` and `blog.html` render identically). 24px is already on the page — it is the Projects card gap (decision 51) and the tabs row's column gap — so no new token, type size, or colour was introduced, and §9 binds in full otherwise: no shadow, gradient, transition, animation, or radius. The identical line goes into all three inline stylesheets at the identical position, because `stylesheets-identical` requires them byte-identical even though only `index.html` has an About panel. The copy, the `mailto:` anchor, the markup, the `<head>` metadata and the JavaScript are untouched. **This narrows decision 56's closing "No CSS, markup pattern, or JavaScript changed"** — that was true of the copy rewrite itself; this row is the spacing that followed from it, and neither row is rewritten in place. Recorded here so the two are not later read as unrelated: the same finding round also corrected `AGENTS.md`, whose Projects paragraph still said ManuAI's 1st-place hackathon line "was kept through that cut on purpose and the About paragraph depends on it" — a dependency decision 56 had made false, and the load-bearing rationale a future session would use to justify keeping the credential. That clause now states that the About paragraph no longer mentions it and that the ManuAI entry is the award's only home in the front-door panels, with `journey.html` narrating the same win separately |
| 58 | **The stack does not change: the hand-written static pages stay, and the admin is built on them with Node functions in `api/`.** Supersedes §7.1's Next.js + MDX + Tailwind commitment and `README.md`'s "will be deleted" | Owner's instruction 2026-09-01, overruling firstmate's plan to build the admin in Next: *"can we not build the admin panel without changing the stack? i like to keep the simplistic html pages."* §7.1 argued that "the admin is a genuine application with authentication, uploads, and an editor" and so justified a framework; that reasoning is overruled, not reinterpreted, and the build proved it thin — the auth is one signed cookie, the editor is one `<textarea>`, and the whole admin has no dependencies and no `package.json`. **What is given up:** no component model, no type checking, and a stylesheet duplicated into every page, so a CSS change is an N-way edit that only CI's `stylesheets-identical` rule makes safe. A generated post page therefore lifts its stylesheet and masthead out of `blog.html` at publish time rather than carrying a fourth copy that could drift. A `package.json` is avoided deliberately: it risks Vercel re-detecting the project as a framework build. §7.1 and §7.4 are rewritten, `README.md`'s "static preview (temporary)" section is retired, and stage 3 of §10 follows |
| 59 | **The admin is gated by a password (`ADMIN_PASSWORD`), not by GitHub OAuth.** Supersedes §6's "Sign in with GitHub, restricted to the `jagong-cmu` account" | Owner's decision 2026-09-01, taken after being told plainly what it costs. **What is given up is a sentence §6 used to make: "No password exists anywhere in this system to be leaked, guessed, or reused." That is no longer true.** A password can be guessed, phished, reused from another site, or written down; a GitHub identity restricted to one account cannot be any of those, and what sits behind this gate commits to a live site under the owner's real name. The owner accepted that to avoid registering an OAuth app and signing in through a second service. What was built around it, and what it does not do: the comparison is timing-safe (`crypto.timingSafeEqual` over SHA-256 digests, so neither the password's value nor its length leaks by timing); a failed attempt costs a fixed delay; repeated failures from one address are throttled, but **that throttle is best-effort only** — serverless instances are stateless and independent, so the counter lives in one warm instance's memory and a distributed or patient attacker simply lands elsewhere. It raises the cost of a naive script and nothing more. **The strength of `ADMIN_PASSWORD` is the actual defence.** The session cookie carries no secret, only an HMAC-signed expiry (`SESSION_SECRET`), and is `HttpOnly`, `Secure`, `SameSite=Strict`, `Path=/`, 12 hours. Every content endpoint verifies it first and returns 401 having done nothing. `ADMIN_PASSWORD`, `SESSION_SECRET`, and `GITHUB_TOKEN` are environment-only and appear in no committed file, no client script, and no response body |
| 60 | **A post's Markdown source is never publicly reachable, and `.vercelignore`'s `*.md` is the whole mechanism** | Firstmate's design 2026-09-01, following from decision 58. Source lives at `drafts/<slug>.md` while unpublished and at `blog/<slug>.md` once out, so a post's state is its location and both states are withheld from the deployment upload by one pattern. The published artefact is the generated `blog/<slug>.html` beside it. That protection keys on the extension and nothing else, so a single non-`.md` file landing in `drafts/` would be served to anyone who guessed the URL — the worst outcome this system can produce — and `check-design-rules.py`'s `drafts-not-servable` rule asserts the invariant rather than trusting it. Do not narrow `*.md`: its comment used to say to, and that advice was written before any content lived in `.md` |
| 61 | **Generated post pages are governed by §9 and checked in CI; the destination allowlist is the one half that does not bind them** | Firstmate's finding 2026-09-01. `check-design-rules.py` no longer works from a hardcoded list of three pages — it discovers public pages by walking the repository, so a post published next year is checked with nobody remembering to add it, and `admin/` is excluded by name rather than by omission. The `zero-external-requests` rule splits: its fetch half (stylesheets, scripts, images, `@import`, `url()`) binds a post page exactly as it binds the front door, but the *navigation* allowlist does not. That list exists because of decision 30 — an agent must not invent a URL for a company it cannot verify — and a post's links are typed by the owner in the editor, so they are confirmed by construction and the list would be a false gate. An `href` using a scheme no reader can follow (`javascript:`, `data:`, `vbscript:`) is now rejected on every page, and the Markdown converter refuses to emit one in the first place |
| 62 | **Post prose gets no monospace font family and no rule beside a blockquote; code and quotations are set off by indent and the browser's own default face** | Firstmate's finding, recorded because both are the obvious thing for a future session to "fix". §9 says "One family", and `check-design-rules.py` fails a second `font-family` declaration, so a monospace stack for `<code>` would need an owner's §9 exception and does not have one; what the site does instead is declare a size from its own three and leave the face to the browser's default for `<code>` and `<pre>`, which is the plain behaviour of plain HTML rather than a second stack chosen here. A blockquote gets depth — indented further than a list so it does not read as one more bullet — because §9 forbids borders-as-styling and a second text colour. Both are live trade-offs the owner may want to revisit; neither is an oversight |
| 63 | **A slug that is already taken is refused, not overwritten** | Owner's decision 2026-09-01, on firstmate's finding. `save()` and `publish()` loaded the post at a slug and, if one was there, wrote over it. The editor derives the slug from the title and only freezes the field after the first save, so two posts whose titles slugify alike — *Notes on RAG* and *Notes on RAG!* — would land on each other: title, date, summary, body and, for a published post, the generated page, replaced in one commit and recoverable only from git history. Both now refuse with **409 and “A post already exists at that slug”**, and the editor shows it on the status line the way it shows every other refusal. The owner chose rejection over a silent merge and over a rename. **Editing is untouched**: the server cannot tell a second post from a re-save of the first by looking at the repository, so the browser sends `create: true` while the slug field is still unfrozen and the check turns on that rather than on a guess. Nothing about the path set changes — `claimSlug()` reads through the same validated slug every write already derives from |
| 64 | **The design checker's declaration scans read CSS, not the whole page** | Owner's decision 2026-09-01, on firstmate's finding, taken over exempting `blog/` from the rules. Decision 61 put generated post pages inside the walk; the scans for `box-shadow`, `text-shadow`, gradients, `@keyframes`, `transition`, `animation`, `@font-face`, the web-font hosts and `prefers-color-scheme` matched raw text line by line, and a post's body is the owner's prose and its rendered code blocks. A post that merely wrote *about* `transition:` — or showed a `box-shadow` in a fenced example — failed `[no-decoration]` on its own page, and it failed **after** the publish commit had landed and Vercel had deployed, so CI went red on a live post that broke nothing and there was no edit that would fix it. Those rules now read `css_lines_of()`: the contents of each `<style>` block plus the value of each inline `style=` attribute, which is real CSS on any page and stays covered. **Only those scans narrowed.** The `href`/`src` fetch scans, `internal-links-resolve`, and `no-phone-number` still read the whole document — a phone number is forbidden in prose as much as in a declaration (§8) — and `border-radius`, `three-type-sizes` and `stylesheets-identical` already parsed `<style>` blocks properly and did not change. `test-design-rules.py` pins both halves: prose and code blocks naming a declaration pass, the same declaration in a `<style>` block or an inline `style=` attribute still fails |
| 65 | **The `api/` functions have their own CI check, run against a stub GitHub API** | Firstmate's finding 2026-09-01, following two defects that only a running function would show. `publish()` staged `drafts/<slug>.md` for deletion unconditionally, but a tree entry with a null sha is rejected for a path that is not in the base tree, so the ordinary first publish — written and published without ever pressing Save draft — and every republish after it would have failed as a bare 500 with the post itself fine; the stub used during the build accepted the absent delete and hid it. And the JSON-LD block interpolated the post's title, summary and date with `JSON.stringify` alone, which does not escape `<`: an HTML parser ends a `<script>` at the first `</script` whatever the JSON quoting, so a title merely mentioning one truncated the block and dropped the rest into the page as live markup — the one place in the renderer where a post's words reached the output without `escapeHtml`, against the guarantee decision 60 and §6 make. Both are fixed at the point of the defect (`posts.locate()`, `jsonForScript()`), and `node .github/scripts/test-api.js` is now the third step of the same CI job: standard library only, no `package.json` and no dependencies, so decision 58 is untouched. The stub refuses a null-sha delete for an absent path the way the real endpoint does, which is what makes the class of defect visible rather than the single instance |
| 66 | **§7.3's sharp variant pipeline is suspended, not pending: step 1's metadata strip binds unchanged, steps 2 and 3 are withdrawn** | Owner's decision 2026-09-01, on firstmate's finding, taken as option A — ship as documented. Decision 58 removed the build step and refuses the `package.json` sharp would need, so §7.3's steps 2 and 3 (fixed-width AVIF/WebP variants generated at build time, served via `srcset`) describe a mechanism this project no longer has. The contradiction was raised rather than left for a future session to rediscover, and the owner chose to record it as a suspension rather than re-specify variant generation around the absent build. **What it gives up:** no pre-generated responsive variants, so an image is served at whatever size it was committed at, and the `-resize` inside the manual `magick` invocation is the only sizing the site does. **What it does not touch:** step 1, the GPS/EXIF strip, which §8 says cannot be disabled — it binds every committed image exactly as before, is satisfied by the `magick` command `AGENTS.md` records, and is enforced structurally by CI's `no-image-metadata` rule (decision 33); and the separate rule that Vercel's runtime image optimizer is never invoked, which is about metered optimization on the Hobby plan and still holds. **Condition for revisiting:** image-heavy content that actually demands responsive variants. Until then this is closed, and the mechanism a re-specification would need is an owner decision, not a gap for an agent to fill |
| 67 | **Two hackathon projects join the Projects panel, newest first: Dojo (HackMIT) and Aria (HackCMU)** | Owner's instruction 2026-10-15. Both are September 2026 builds, so they go above ManuAI with Dojo first, and the three existing cards keep their order. Neither carries a prize, so neither description names one. **Links, confirmed by the owner:** Dojo's title links to its repository, `https://github.com/jagong-cmu/buildersystem`, which the existing `github.com/jagong-cmu` prefix already permits. Aria's title — the name the app shows on screen, chosen by the owner over the repository's working name *Karaoke Arena* — links to the live site, `https://karaoke-arena.vercel.app`, now added to `ALLOWED_LINK_PREFIXES` on this confirmation, and its repository `https://github.com/jagong-cmu/hackcmu-project` sits in a Repository row the way PatientScope's does. The owner supplied both images and each is cropped to the shared 12:5 ratio and stripped with the recorded `magick` invocation, and carries `loading="lazy"` (decision 54). `projects/dojo.png` is the build-guide screen with the glasses feed. `projects/aria.png` is one frame of the owner's Aria demo recording, grabbed with `ffmpeg` and then put through the same `magick` command. **That frame shows a second person, the owner's teammate, and the owner confirmed on 2026-10-15 that he agreed to appear** — confirmed before the file shipped because git history is public and permanent, on the terms decision 55 sets. The crop removes the caption that named him. It is a confirmation for this file only: a different frame or a wider crop needs its own |
| 68 | **The site is redesigned after okfrank.com; §9 is rewritten around it** | Owner's instruction 2026-12-25: "do a replica of this site... redesigned based on this website's style, color scheme". The fixed split name, streamed bio, quiet link row and square image grid replace the tabbed About/Work/Projects front door, the headshot, the Work logos and the rounded Projects cards, so decisions 36, 41–53 and 56–57 are history. Copy is first person (the reference writes in the third person; the owner's own voice on this site and blog is first person) and adds Hardbook, the owner's current company, from the owner's own records because LinkedIn refuses automated reads. CI follows: `RADIUS_EXEMPT_SELECTORS` is emptied, and the motion ban becomes `reduced-motion`, which permits motion only beside a `prefers-reduced-motion: reduce` block. The font is the system stack rather than the reference's self-hosted face, keeping decision 37 intact |
| 69 | **Hardbook links to `https://hardbook.io`, and the owner is its co-founder** | Owner's confirmation 2026-12-25, recorded as decision 30 requires before a destination joins `ALLOWED_LINK_PREFIXES`. The URL had been seen only in a co-founder's email domain, so it stayed unlinked until confirmed |
| 70 | **Projects move to their own page, `projects.html`; the home page grid shows the owner's photography instead** | Owner's instruction 2026-12-25, pointing at okfrank.com's photo grid and at the owner's Unsplash profile (`unsplash.com/@jonathangongphotography`, 160 photos). The 18 most recent are committed to `photography/`, long edge capped at 1400px (about 4.2MB together, each `loading="lazy"`), not all 160: the site has no resize pipeline (decision 66), so every photo is a full-size download, and committing the whole portfolio would weigh tens of megabytes in a public repository. The selection is a default for the owner to change. Unsplash's CDN files carry ICC and other APPn segments, which `no-image-metadata` refuses, so each was rewritten keeping only the segments that decode the image. Several of Unsplash's generated descriptions were vague or wrong (it called the Art Museum steps "a set of stairs"), so every alt text was checked against the photo and rewritten where needed |
| 71 | **More negative space: the body steps down to `clamp(20px, 1.85vw, 28px)` at line-height 1.6, and the gaps open up site-wide** | Owner's instruction 2026-12-25 that the site felt too close together. Measured beside okfrank.com at 1392x882: the photo grids matched, but the bio (117 words against okfrank's 70) ran 656px tall from just under the name and spilled past the first screen. At the new size it starts 220px down and runs 453px (okfrank: 238px and 416px). The copy was left alone; trimming it is the other lever and is the owner's call |
| 72 | **The bio drops 996 Ventures, expands Corgi, and ends on fun projects: the CMU Simulator (`https://cmu-simulator.vercel.app`) and Mellion (`https://mellion.fun`)** | Owner's instruction 2026-12-25 to remove the 996 line, focus on Corgi, and link the deployments of "the cmu sim and cmu krillion", then: "cmu krillion is called mellion". The simulator's deployment is named in its repo's homepage field; `mellion.vercel.app` redirects to `mellion.fun`, titled "Mellion: The Daily CMU Trivia Game". Both join `ALLOWED_LINK_PREFIXES` on that confirmation. The Corgi detail is the owner's own wording from the former Work entry. ManuAI, Aria and Dojo leave the bio; they remain on the Projects page |
| 73 | **Framed pictures, icon links, and the owner's X profile (`https://x.com/randomuserforj`)** | Owner's instruction 2026-12-25: frame every image for contrast and definition, leave the tech stack out of the Corgi Cafe app, add the X profile, and show icons in place of the words LinkedIn and GitHub. Every image (home photographs, project screenshots, the viewer, journey photos, post images) gets a white mat inside a dark hairline: a border and padding, not a shadow or a radius, so `no-decoration` still holds. The icons are inline SVG paths (no request), drawn in `currentColor` so they grey on hover like the words beside them, each with an `aria-label`. The X profile joins `ALLOWED_LINK_PREFIXES` and the JSON-LD `sameAs` |
| 74 | **Pictures respond to the mouse** | Owner's instruction 2026-12-25: an animation on every image as the mouse passes over it. A framed picture lifts 6px and grows 2.5% while its hairline darkens to ink, easing in over 0.45s. Only under a fine pointer that can hover, so a tap on a phone does not leave a picture stuck raised, and switched off entirely under `prefers-reduced-motion: reduce`. A transform, not a shadow, so `no-decoration` holds |
| 75 | **The home page shows landscape photographs only, all one shape** | Owner's instruction 2026-12-25: no mix of portrait and landscape, only landscape images of the same dimensions. The five portrait photographs leave the grid (red-and-white-tower, tree-lined-road, moon-tall, guitar-sign, autumn-street), and the files with them. Twelve remain, every one 1400 by 933 (3:2), so they fill the grid's three, two and one columns with no orphan row; red-ornaments leaves to make it twelve, holiday-bow already standing for the season. Project screenshots were already all one landscape shape (1080 by 450) |
| 76 | **Pictures pixelate under the mouse; the frames are gone** | Owner's instruction 2026-12-25: remove the borders on the images and pixelate them on hover instead. Supersedes the frames of decision 73 and the lift of decision 74. On a mouse's entry a canvas is laid over the picture and redrawn at 72, 36, 20, 12, 8 blocks across and back up to 140, 50ms a frame, then removed: half a second of breaking into blocks and resolving. CSS has no pixelate filter, so a few lines of inline script do it, on the home page, Projects and Journey. Same-origin images, so the canvas is never tainted. Mouse only; nothing at all under `prefers-reduced-motion: reduce` |
| 77 | **No Pittsburgh clock** | Owner's instruction 2026-12-25: remove the line showing the time in Pittsburgh. The contact row ends at Blog; the clock's markup, script and `.time` rule are gone |
| 78 | **Links to other sites open in a new tab** | Owner's instruction 2026-12-25: make all external links open a new page, not the links within the site. Every absolute `http(s)` link carries `target="_blank" rel="noopener noreferrer"`, on the hand-written pages and, through `api/_lib/markdown.js`, in posts. Links between the site's own pages and the `mailto:` link stay as they were |
