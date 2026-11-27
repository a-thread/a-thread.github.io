# The site

What each file is, how to edit the pages, and where the design comes from.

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

