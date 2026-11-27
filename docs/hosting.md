# Hosting

Where the site is served from, its DNS and email records, and the plan for moving Tern's old URLs here.

## GitHub Pages and DNS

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
