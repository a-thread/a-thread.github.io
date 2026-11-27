# purlieus.dev

The website of Purlieus LLC, a Maine software company, and of its first app,
Tern. Plain HTML and one stylesheet: no build step, no JavaScript.

Live at <https://purlieus.dev>, served by GitHub Pages from `main`. Pushing
to `main` deploys.

## Pages

| File                             | URL                     | What it is                                     |
| -------------------------------- | ----------------------- | ---------------------------------------------- |
| `index.html`                     | `/`                     | Purlieus: who we are, and Tern as our first app |
| `tern/index.html`                | `/tern/`                | Tern: who it's for, features, data, store links |
| `tern/support/index.html`        | `/tern/support/`        | Support (App Store Support URL)                |
| `tern/privacy/index.html`        | `/tern/privacy/`        | Privacy policy                                 |
| `tern/delete-account/index.html` | `/tern/delete-account/` | Deleting an account (Google Play deletion URL) |
| `tern/delete-data/index.html`    | `/tern/delete-data/`    | Deleting data but keeping the login            |
| `404.html`                       | any unknown path        | Not found                                      |

Everything else: `styles.css` (all styles, light and dark), `assets/fonts/`
(Fraunces and Manrope, self-hosted, SIL Open Font License), `assets/img/`
(logo, favicons, Tern icon and screenshots), `assets/brand/` (logo PNGs for
store developer profiles), `apple-touch-icon.png` (Tern's home-screen icon),
`CNAME` (the custom domain) and `.nojekyll` (serve
files as-is).

## Editing

- **No templates.** Each page has its own copy of the header and footer. When
  you change one, change all seven HTML files.
- **Two headers.** The Purlieus header is on the home and 404 pages. Pages
  under `/tern/` use Tern's header, with Purlieus as a small parent link and
  Tern's icon and favicon.
- **Root-relative links** (`/styles.css`, `/tern/privacy/`), so the site only
  works at the root of a domain.
- **Wording.** The Purlieus introduction is the owner's own. Wording about
  Tern comes from `docs/store-listing.md` in the Tern repository; update it
  here when the listing changes.
- **Legal pages** are copies of `docs/index.html`, `docs/delete-account.html`
  and `docs/delete-data.html` in the Tern repository, with only the header,
  footer, styles and links changed. Keep the two in step until the Tern copies
  are retired (see below).
- **Store buttons** on `/tern/` say "coming soon". The `TODO(owner)` comments
  next to them hold the real links to swap in once Tern is live.

## Preview locally

Serve the folder from its root, then open the address it prints:

```
npx serve .
```

Opening files directly (`file://`) won't find `/styles.css`.

## Design

Colours come from Tern's theme (`src/shared/theme/index.ts` in the Tern repo):
paper `#f5f3ee`, ink `#26262b`, glacier and aurora for accents, and coral
`#c23a19` only for primary actions. Dark mode follows the visitor's system
setting.

The Purlieus mark is a tree in an open doorway, in `#004b30` (`#8fd9c4` in
dark mode). `assets/img/purlieus-mark.svg` is the full mark;
`assets/img/purlieus-favicon.svg` is a simplified version for 16 to 32 px.
The PNGs in `assets/brand/` were rendered from the SVG; re-export them if it
changes.

## Hosting and DNS

- **GitHub Pages:** repository `a-thread/purlieus`, branch `main`, folder
  `/`, custom domain `purlieus.dev` (verified for the `a-thread` account),
  HTTPS enforced. `.dev` only works over HTTPS.
- **DNS is at GoDaddy.** The website records are:
  - `A` on `@`: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`,
    `185.199.111.153`
  - `AAAA` on `@`: `2606:50c0:8000::153`, `2606:50c0:8001::153`,
    `2606:50c0:8002::153`, `2606:50c0:8003::153`
  - `CNAME` `www` → `a-thread.github.io`
  - `TXT` `_github-pages-challenge-a-thread`: GitHub's domain verification
- **Email** (`admin@purlieus.dev`) is Microsoft 365 through GoDaddy. Its
  records (`MX`, `autodiscover`, the `_domainkey` DKIM CNAMEs, `msoid`, SPF and
  the Microsoft `TXT` on `@`, `_dmarc`, and the Lync/SIP records) must stay as
  they are.

## Moving Tern's old URLs here

Installed copies of Tern and its first store listings link to
`https://a-thread.github.io/tern/`. Those addresses must keep working, so the
Tern repository should replace its pages with redirects:

| Old                                                   | New                                         |
| ----------------------------------------------------- | ------------------------------------------- |
| `https://a-thread.github.io/tern/`                    | `https://purlieus.dev/tern/privacy/`        |
| `https://a-thread.github.io/tern/delete-account.html` | `https://purlieus.dev/tern/delete-account/` |
| `https://a-thread.github.io/tern/delete-data.html`    | `https://purlieus.dev/tern/delete-data/`    |

GitHub Pages has no server-side redirects, so each old page becomes a small
page with `<meta http-equiv="refresh">`, a `<link rel="canonical">` and a
plain link to the new address. Then point the app and store listings at
`purlieus.dev` directly.
