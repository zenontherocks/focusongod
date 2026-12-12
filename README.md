# Focus On God — website

A plain HTML/CSS/JS site (no build tools required). Just open `index.html`
in a browser to preview, or upload the whole folder to any static host
(Netlify, GitHub Pages, etc.).

## Pages

- `index.html` — the book sale section (fully built) — this is the site's landing page
- `trinity.html` — "Trinity of Life Advocate," a holistic wellness
  consulting practice (fully built) — four core services, scope-of-
  practice/compliance copy, rates, and a link to the printable intake
  form, see below
- `intake-form.html` — standalone, print-optimized Client Intake &
  Informed Consent Form for Trinity of Life Advocate, linked from
  `trinity.html`. No navbar/footer by design (it's not a page to browse,
  it's a document to print or save as a PDF) — has its own "Print / Save
  as PDF" button. `files/trinity-intake-consent-form.pdf` is a pre-
  generated PDF of the same content (see "Regenerating the intake form
  PDF" below), linked as the direct download next to the printable page.
- `jewelry.html` — "Jewelry/Other for Sale" (fully built, but **hidden
  from the navbar** — see below) — listings managed via `admin.html`,
  see further down
- `dog-treats.html` — "Mack's Snacks" (fully built, but **hidden from
  the navbar** — see below) — same hero/detail/checkout pattern as the
  book page, see below
- `admin.html` — password-protected console for adding, editing, and
  removing jewelry listings, see below

### Jewelry and Dog Treats are hidden, not deleted

The site pivoted to feature Trinity of Life Advocate instead of selling
jewelry/other items and dog treats, so `js/site-shell.js`'s navbar no
longer links to `jewelry.html` or `dog-treats.html`. Everything else is
untouched on purpose: both pages, `admin.html` and its jewelry listing
management, every `src/routes/jewelry-*.js` Worker route, and all
existing listings data/images are still fully live at their direct
URLs — nothing was deleted. If either page is wanted back, restoring the
two entries in `js/site-shell.js`'s `links` array is the entire job.

This is a deliberate, low-risk choice given these pages' real-world
history: unlike the old `discussion.html` (see below), nothing about
hiding jewelry/dog-treats from the navbar introduces a new way for
someone to reach something they shouldn't — admin writes were already
password-gated, and simply not linking to a page doesn't expose
anything that wasn't already reachable by anyone who had the URL.

There used to be a `discussion.html` — a login-free chat page. It was
removed entirely (page, admin sections, Worker routes, the D1 database)
after it became a way for a stalker to keep contacting the site owner
even with the page hidden and unlinked — hiding the front-end didn't
stop direct requests to the still-live API underneath it. If a public
discussion feature comes back later, it needs real moderation/abuse
controls designed in from the start, not bolted on after the fact.

## Regenerating the intake form PDF

`files/trinity-intake-consent-form.pdf` is a static, pre-generated file
committed to the repo — it is not built on the fly. After editing
`intake-form.html` or `css/intake-form.css`, regenerate it by serving
the site locally and printing the live page with headless Chrome:

```
python3 -m http.server 8940 &
google-chrome --headless --disable-gpu --no-sandbox --disable-dev-shm-usage \
  --print-to-pdf=files/trinity-intake-consent-form.pdf \
  --no-pdf-header-footer \
  http://localhost:8940/intake-form.html
```

Then re-check the page count/layout (`pdfinfo files/trinity-intake-consent-form.pdf`)
before committing — the printable page's CSS uses `break-inside: avoid`
only on the small per-clause blocks in Section 3, deliberately not on
whole `<section>`s, since avoiding a break on an entire tall section
can force it onto a fresh page and waste a page per section.

## Editing text

Open the relevant `.html` file in any text editor and change the text
between the tags. Lines marked `<!-- PLACEHOLDER COPY -->` are meant to
be replaced with real content.

## Swapping in real images

Drop your image files into the matching folder using these exact names —
no code changes needed, the pages will pick them up automatically:

- `images/book/hero-bg.jpg` — background photo behind the book page's top banner
- `images/book/cover.jpg` — the book cover photo
- `images/dog-treats/hero-bg.jpg` — background photo behind the dog treats page's top banner
- `images/dog-treats/cover.jpg` — a real product photo of the treats

Until real dog treats photos exist, both of those spots show
`images/dog-treats/placeholder.svg` (a simple drawn dog-bone graphic) as
a stand-in — it's a second background layer behind the `hero-bg.jpg` /
`cover.jpg` slot, so dropping in the real photos with those exact
filenames works with zero code changes, same as everywhere else.

## Checkout popup

The book (`index.html`), dog treats (`dog-treats.html`), and jewelry
(`jewelry.html`) pages all share one popup pattern, driven by a single
script: `js/checkout-modal.js`. Each page has its own `#checkout-modal`
markup (same structure every time — copy it from an existing page if a
new section needs it), and any number of `.buy-button` elements telling
the modal what to sell. A button's `data-item-*` attributes are all the
script needs:

- `data-item-title` — used to build the order subject and the Venmo note
- `data-item-price` — a plain number string, e.g. `"34.95"`
- `data-item-subject` — text for the shipping form's hidden `_subject`
  field, so Formspree emails arrive labeled with what was ordered
- `data-item-heading` (optional) — payment-step heading prefix, defaults
  to "Complete Your Purchase" if omitted

Book and dog treats each have one hardcoded `.buy-button` with these
attributes set directly in the HTML. The jewelry page instead has one
per listing, rendered dynamically by `js/jewelry-listings.js` from
whatever's in `data/jewelry-listings.json` — so its payment links and
subject line are always correct without any code changes when a listing
is added, priced, or removed through `admin.html`.

Clicking any `.buy-button` opens the shared popup to two steps shown one
at a time:

1. **Shipping form** — collects name/address so orders can be shipped.
   Submits over `fetch` to `/api/shipping-submit` (a Worker route, see
   "Spam prevention" below for why it's not a direct Formspree
   `action` URL anymore), so the page never reloads. That route
   forwards valid submissions on to Formspree
   (`https://formspree.io/f/meaqdvbv`), which emails straight to the
   inbox that endpoint was created with and also shows up in the
   Formspree dashboard. Free tier: 50 submissions/month, resets
   monthly. To point every page at a different Formspree form later,
   change `FORMSPREE_URL` in `src/routes/shipping-submit.js` (one
   place now, instead of each page's form `action`).
2. **Payment step** — shown automatically once the shipping form succeeds
   (no page navigation, no second click). Has the three payment buttons
   (CashApp, PayPal, Venmo), all pointed at the same three accounts —
   `$FocusonGod4ever`, `focusingongod`, and `irishjam7` respectively —
   with the amount and Venmo note filled in from whichever `.buy-button`
   was clicked.

To change a book/dog-treats price, just update that page's one
`.buy-button`'s `data-item-price` (and the button's own visible text,
which isn't derived automatically since it doesn't need to be). Jewelry
prices are set per-listing through `admin.html` and need no HTML edits
at all.

The popup closes via its X button, clicking outside it, or the Escape
key, and returns focus to the button that opened it.

### Spam prevention

The shipping form's real destination — Formspree — is never visible to
the browser. Each page's `<form action="/api/shipping-submit">` posts
to a Cloudflare Worker route (`src/routes/shipping-submit.js`) that
validates the submission and only then forwards it server-side to the
actual `https://formspree.io/f/meaqdvbv` endpoint (a constant in that
file, not a secret — hiding it from public HTML is the point, not
hiding it from the repo).

This exists because of a specific spam pattern: submissions arriving
with *only* the optional Address Line 2 field filled (garbage like
"1337 1337") and every required field empty. That could only happen by
skipping this site's page entirely — the browser's own `required`
attributes make that impossible through the real form — which means it
was a script hitting the public Formspree URL directly. That's a
common, low-effort form of spam: crawlers scan public sites for
`formspree.io/f/<id>` URLs and blast generic templated field-name
guesses at whatever they find, hoping a name or two matches. Since the
URL used to sit in plain HTML, anyone (or anything) that viewed page
source had it.

Routing through our own Worker route closes that off two ways:
1. The Formspree URL itself is no longer visible in anything the
   browser downloads, so it can't be scraped and targeted directly
   from this site's pages anymore.
2. `handleShippingSubmit` re-checks the same required fields (name,
   address line 1, city, state, zip) *server-side*, where skipping the
   page's HTML/JS doesn't help — a request missing any of them is
   rejected with a 400 before it ever reaches Formspree.

The hidden honeypot field (`<input name="_gotcha">`, invisible and
unreachable by keyboard, styled via the shared `.visually-hidden-field`
class in `css/styles.css`) is still there and still checked — now by
our own route rather than relying on Formspree to recognize the field
name, though it does that too as a second layer. If it arrives filled
in, the route returns a normal-looking success without forwarding
anything, so whatever filled it never learns it was caught.

Our own `/api/shipping-submit` endpoint is still a public, unauthenticated
URL in principle (it has to be — real customers aren't logged in), so
a determined script could still find and hit it with fabricated-but-
complete fields that pass validation. If that starts happening, the
next steps up are Formspree's reCAPTCHA/custom spam-rule features
(gated behind their paid plan, $15/mo as of writing) or basic per-IP
rate-limiting on this route itself.

We deliberately did *not* reorder the flow to require payment before
sending the shipping form: there's no way to verify a CashApp/PayPal/
Venmo payment actually happened (those are just links to external
apps, no callback to this site), and the actual spam here was arriving
via direct API calls that don't go through this page's steps at all —
reordering them wouldn't have touched that.

**Regression this proxy caused, now fixed:** routing through our own
Worker turned a real customer's order into a lost one. Their checkout
completed normally — the page showed the payment step, they paid — but
the shipping details never reached the inbox. The cause: this route's
own `fetch()` to Formspree is a server-to-server call with no browser
attached, so it carries no `Referer` header at all. If a Formspree
form has "Restrict to Domain" turned on (a legitimate anti-abuse
setting, and the likely reason the friend didn't notice it was even a
risk), a missing or non-matching Referer doesn't get rejected outright
— Formspree still returns a normal-looking success, but files the
submission under spam instead of emailing it. `handleShippingSubmit`
now forwards the incoming request's real `Referer` (present on any
genuine same-origin submission from this site) — or `SITE_ORIGIN` as a
fallback if one's ever missing — plus an `Origin` header, on the
outgoing Formspree request, restoring what a direct browser submission
would have sent. **If a similar gap shows up again: check Formspree's
spam folder first** — a "missing" order may well be sitting there, not
actually gone.

## Jewelry/Other for Sale — admin console (no eBay involved)

An eBay-based sync was tried and abandoned (bot-protection blocked
scraping, and once switched to eBay's official API, the seller's
Production keyset turned out to be disabled pending an eBay compliance
process he didn't want to deal with). `jewelry.html` is now fully
self-hosted: listings live in `data/jewelry-listings.json`, managed
through `admin.html`, a password-protected page for adding, editing,
and removing listings — no third party involved at all.

**How it works:**

- `admin.html` + `js/admin.js` — the console itself. Enter the admin
  password once (stored in `sessionStorage`, so it's re-asked each new
  browser session) to unlock a form (photos, videos, title, optional
  description, price) and a list of current listings, each with Edit
  and Delete buttons. A listing needs **at least one photo or video**
  (either alone is fine) and can have **up to 8 photos** and **1 short
  video** — one file input accepts a mix of both (multiple files), each
  photo resized/compressed client-side (max 1200px on the long edge,
  JPEG) before upload, to keep things fast and the repo lean. Videos
  aren't compressed client-side (no build tools on this site to run
  something like ffmpeg.wasm) — instead the one video a listing can have
  is capped at **16MB** (roughly 9-10 seconds at a typical phone
  bitrate), chosen to stay well under Cloudflare Workers' 128MB memory
  ceiling once you account for base64 inflation and multiple in-memory
  copies during upload — the cap is deliberately per-listing rather than
  per-file (i.e. only 1 video allowed, not 2 smaller ones) so it can be
  this generous without the *combined* size of everything in one upload
  request (photos + video) risking that ceiling. A listing with more
  than one photo/video shows a small "+N" badge (and a video badge) on
  its thumbnail in the admin list.
  - **HEVC videos are rejected at upload time.** iPhones default to
    recording video as HEVC (H.265), which every major browser besides
    Safari fails to decode at all — not a quality issue, just a silent
    "no supported format" failure once it's live. Since this site has no
    build tooling to transcode video, both the admin console (before
    upload) and the server (as a backstop) check for HEVC and reject it
    with a message pointing to the fix: iPhone Settings → Camera →
    Formats → "Most Compatible", which records H.264 instead — then
    re-record or re-export and try again.
  - Clicking **Edit** repopulates the same form (title, description,
    price, and the listing's current photos/videos as removable
    thumbnails — click a thumbnail's &times; to drop it) instead of a
    separate dialog, and switches the submit button to "Save Changes"
    with a "Cancel Edit" button to back out. New photos/videos can be
    added alongside whatever existing ones are kept, up to 8 photos / 1
    video total.
- This site actually deploys as a **Cloudflare Worker with static
  assets** (not classic "Pages" — that distinction matters for how the
  backend is wired up). `wrangler.jsonc` at the repo root configures
  it: `assets.directory` serves every file in this repo (minus the
  handful listed in `.assetsignore`, like `src/` and this README) as
  the static site, and `main` points at `src/worker.js`, a small Worker
  script that only runs for requests that *don't* match a static file
  — i.e. just our API routes below; every normal page/image/CSS
  request is served directly without the Worker running at all.
- `src/worker.js` routes `/api/jewelry-create`, `/api/jewelry-update`,
  `/api/jewelry-delete`, and `/api/jewelry-auth-check` (each
  implemented in `src/routes/`, shared GitHub-API helpers in
  `src/lib/github.js`) to the matching handler. They check the
  password, then use the GitHub Contents API to commit the
  added/removed image(s)/video(s)
  (`images/jewelry/<id>-<index-or-suffix>.<ext>` and
  `videos/jewelry/<id>-<index-or-suffix>.<ext>`) and the updated
  `data/jewelry-listings.json` **directly to `main`** — which triggers a
  normal deploy, same as any other change to this site. That means
  adding, editing, or deleting a listing takes roughly **30-90 seconds**
  to actually appear live (a real deploy happens, and with several
  photos/videos, several GitHub API calls happen first) — that's
  expected, not a bug. Editing only deletes the specific photos/videos
  you removed and only uploads the specific ones you added — untouched
  files are left alone.
- `js/jewelry-listings.js` — renders `data/jewelry-listings.json` into
  the grid of cards on `jewelry.html` (title, price, description, and
  each listing's combined `images`/`videos`). A listing with more than
  one photo/video gets left/right arrows and a "1 / N" counter directly
  on its card (photos first, then videos); video slides show a muted,
  silent preview with a play-icon overlay. Clicking the current
  photo/video opens it full-size in a lightbox (with real playback
  controls for video) with its own left/right arrows (also usable via
  the ArrowLeft/ArrowRight keys) — closes via its X button, clicking
  outside it, or Escape, same convention as the checkout popup.

**One-time setup required** (two secrets in the Cloudflare dashboard —
Workers & Pages → this project → Settings → Variables and secrets —
**not** GitHub secrets, a different place):

- `ADMIN_PASSWORD` — whatever password should unlock `admin.html`.
  Pick something only you and your friend know.
- `GITHUB_TOKEN` — a GitHub personal access token with write access to
  this repo (Settings → Developer settings → Personal access tokens on
  GitHub → generate one scoped to just this repository, contents:
  read/write). This is what lets the Worker commit changes on his
  behalf.

Until both secrets are set, `admin.html` will unlock (or reject) based
on `ADMIN_PASSWORD`, but any create/delete will fail with a clear error
if `GITHUB_TOKEN` is missing or lacks permission.

**Cleanup:** the two now-unused `EBAY_APP_ID` / `EBAY_CERT_ID` GitHub
repository secrets from the abandoned eBay attempt can be deleted
(GitHub → repo → Settings → Secrets and variables → Actions) — they're
not doing anything anymore.

**Security note:** `admin.html` is reachable by anyone who knows its
URL, but nothing on it works without the correct password (checked
server-side on every request) — this is a lightweight, appropriate
level of protection for a small personal site, not enterprise-grade
auth. Treat the admin password and the GitHub token as real secrets.

## Shared navbar/footer

The navbar and footer are shared across every page and defined once in
`js/site-shell.js`. Edit that file to change the menu or footer text
everywhere at once — you shouldn't need to edit the navbar HTML on each
page individually.
