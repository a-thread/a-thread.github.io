# purlieus.dev

The website of Purlieus LLC, a Maine limited liability company that makes
Tern. Plain HTML and one stylesheet: no build step, no JavaScript. Deploy the
repository root as-is.

## Layout

| Path                            | URL                                    | What it is                                                    |
| ------------------------------- | -------------------------------------- | ------------------------------------------------------------- |
| `index.html`                    | `https://purlieus.dev/`                | Company home page: Tern, store links (placeholders), contact |
| `tern/index.html`               | `https://purlieus.dev/tern/`           | Tern's page: features, data, store links (Marketing URL) |
| `tern/privacy/index.html`       | `https://purlieus.dev/tern/privacy/`   | Tern privacy policy                                           |
| `tern/delete-account/index.html`| `https://purlieus.dev/tern/delete-account/` | How to delete a Tern account (Google Play deletion URL) |
| `tern/delete-data/index.html`   | `https://purlieus.dev/tern/delete-data/` | How to delete Tern data but keep the login                  |
| `tern/support/index.html`       | `https://purlieus.dev/tern/support/`   | Tern support (App Store Support URL)                          |
| `404.html`                      | any unknown path                       | Not-found page (both hosts serve it automatically)            |
| `styles.css`                    |                                        | Shared styles, light and dark (`prefers-color-scheme`)        |
| `assets/fonts/`                 |                                        | Fraunces and Manrope, self-hosted (SIL Open Font License)     |
| `assets/img/`                   |                                        | Purlieus mark and favicons; Tern icon, favicon, screenshots   |
| `assets/brand/`                 |                                        | Purlieus logo PNGs (512, 1024, transparent) for store profiles |
| `apple-touch-icon.png`          |                                        | Tern home-screen icon (Tern pages); Purlieus pages use `assets/img/purlieus-touch-icon.png` |
| `CNAME`                         |                                        | Custom domain for GitHub Pages (ignored by Cloudflare Pages)  |

### Design

The colours come from Tern's theme (`src/shared/theme/index.ts` in the Tern
repo): paper `#f5f3ee` and ink `#26262b`, glacier, water and aurora for
accents, and coral `#c23a19` kept for primary actions, as in the app. The
layout follows the a-thread portfolio: a sticky blurred header, small
uppercase eyebrow labels, a hero and a dark footer. Dark mode follows the
visitor's system setting.

The company introduction at the top of the home page (what Purlieus makes,
and *purlieus*: "a person's usual haunts") is the owner's own wording. The home page shows Tern as a short feature
with an "Explore Tern" button to `/tern/`, which holds the rest.
Wording about Tern on the home page comes from the Tern repo's
`docs/store-listing.md` (name, subtitle, promotional text and the "Your data
is yours" bullets). Update it here when the listing changes.

Fonts are served from this site rather than Google Fonts, so loading a page
sends nothing to a third party. The images were resized from Tern's
`assets/icon.png` and `assets/store/*.png`; replace them when the store
screenshots change.

Pages have one of two headers: the Purlieus header (home, 404) or Tern's
header (every page under `/tern/`), where Purlieus is a small parent link.
Headers and the footer are repeated in every page (there is no build step).
When you change one, change it in all seven HTML files.

Pages link to each other and to `/styles.css` with root-relative paths
(`/tern/privacy/`), so the site must be served from the root of a domain, not
from a sub-path like `user.github.io/purlieus/`.

The three legal pages are copies of `docs/index.html`, `docs/delete-account.html`
and `docs/delete-data.html` in the Tern repository, with only the stylesheet,
the site header and footer, and links between them changed. When the wording
changes in one place, change it in the other (or retire the Tern copies once
the redirect below is in place).

To preview locally, serve the folder from its root, for example
`npx serve .` or `python -m http.server`, and open `http://localhost:<port>/`.
Opening the files directly with `file://` will not resolve `/styles.css`.

## Deploy

`.dev` is on the HSTS preload list: browsers only ever connect over HTTPS, so
the site must have a valid certificate before anyone can open it. Both options
below issue one automatically.

### Option A: Cloudflare Pages

1. Push this repository to GitHub (or GitLab).
2. In Cloudflare, go to **Workers & Pages › Create › Pages › Connect to Git**
   and pick the repository.
3. Build settings: framework preset **None**, build command empty, build
   output directory `/`. Production branch `main`.
4. After the first deploy, open the project's **Custom domains** tab and add
   `purlieus.dev` (and `www.purlieus.dev` if you want it). If the domain's DNS
   is on Cloudflare, the records are created for you; otherwise add the CNAME
   it shows you at your DNS host.
5. Optional: add a redirect from `www.purlieus.dev` to `purlieus.dev` with a
   Cloudflare Redirect Rule (or a `_redirects` file).

### Option B: GitHub Pages

1. Push this repository to GitHub.
2. In the repository, go to **Settings › Pages**, set **Source** to
   **Deploy from a branch**, branch `main`, folder `/ (root)`.
3. Under **Custom domain**, enter `purlieus.dev` (the `CNAME` file in this
   repository already says so). Verify the domain for your account or
   organization under **Settings › Pages › Verified domains** to stop
   takeovers.
4. At your DNS host, point the apex at GitHub Pages:
   - `A` records for `purlieus.dev`: `185.199.108.153`, `185.199.109.153`,
     `185.199.110.153`, `185.199.111.153`
   - `AAAA` records for `purlieus.dev`: `2606:50c0:8000::153`,
     `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`
   - `CNAME` for `www`: `<your-github-user-or-org>.github.io`
5. Once the certificate is issued, tick **Enforce HTTPS**.

Check the current values in GitHub's and Cloudflare's own documentation
before entering them; they rarely change, but they can.

## DNS and email the owner still has to set up

Current setup: the site is served by GitHub Pages from `a-thread/purlieus`
(branch `main`, root folder). DNS is at GoDaddy (`domaincontrol.com`), and
`admin@purlieus.dev` is Microsoft 365 through GoDaddy, which already has its
`MX`, SPF and DMARC records. Leave those alone when changing the website
records.

- **Website records**: the A/AAAA/CNAME records above (GitHub Pages) or the
  custom-domain records Cloudflare Pages asks for.
- **Receiving mail for `admin@purlieus.dev`**: set up forwarding, for example
  with Cloudflare Email Routing (free, adds its own `MX` and `TXT` records) or
  your registrar's forwarding, and send a test message. App Store, Google Play
  and the legal pages all give this address, so it must work before
  submission.
- **Sending mail as `admin@purlieus.dev`** (only if you reply from that
  address, for example through a mail provider or Gmail's "Send mail as"):
  - **SPF**: one `TXT` record on `purlieus.dev`, such as
    `v=spf1 include:<your-provider's-spf-domain> ~all`. Only one SPF record
    is allowed; merge includes if you use more than one service (Cloudflare
    Email Routing's forwarding include, for example).
  - **DKIM**: the `TXT` or `CNAME` records your sending provider gives you.
  - **DMARC**: a `TXT` record on `_dmarc.purlieus.dev`, starting with
    `v=DMARC1; p=none; rua=mailto:admin@purlieus.dev` and tightening to
    `p=quarantine` or `p=reject` once reports look clean.
- **If you never send from the domain**, publish `v=spf1 -all` (unless
  forwarding needs an include) and `v=DMARC1; p=reject;` so nobody can spoof
  it.

## Moving Tern's old URLs here

Installed copies of Tern and its store listings currently link to
`https://a-thread.github.io/tern/` (served from the Tern repository's `docs/`
folder). Those URLs must keep working. Later, the Tern repository should
redirect them here:

| Old                                                    | New                                         |
| ------------------------------------------------------ | ------------------------------------------- |
| `https://a-thread.github.io/tern/`                     | `https://purlieus.dev/tern/privacy/`        |
| `https://a-thread.github.io/tern/delete-account.html`  | `https://purlieus.dev/tern/delete-account/` |
| `https://a-thread.github.io/tern/delete-data.html`     | `https://purlieus.dev/tern/delete-data/`    |

GitHub Pages has no server-side redirects, so this is done in the Tern repo
with small pages that use `<meta http-equiv="refresh">` plus a
`<link rel="canonical">` and a plain link to the new address. Then update the
store listings and the app to link to `purlieus.dev` directly.

## Logo

The Purlieus mark is a tree inside an open doorway: `assets/img/purlieus-mark.svg`
(full mark, with the rings) and `assets/img/purlieus-favicon.svg` (16-32px
version without rings). Both use `#004b30` and switch to `#8fd9c4` in dark
mode. The Purlieus header, home page and 404 use them; Tern's pages keep
Tern's bird. `assets/brand/` has PNG exports for the App Store and Google
Play developer profiles, rendered from the SVG; re-export them if the SVG
changes.
