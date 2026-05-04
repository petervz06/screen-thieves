# screenthieves.com — Flipped operator console

Internal admin dashboard for [Flipped](https://useflipped.com).

Lives at the apex `screenthieves.com` so it's deliberately
separated from the customer-facing `useflipped.com`.  Auths via the
`X-Admin-Key` saved to the browser's localStorage; no other auth
surface.  Read-only by default — POST/DELETE actions are gated by the
same key.

## Why a separate domain
- **Identity isolation**: friends visiting the marketing site can't
  stumble into operator endpoints.
- **CORS containment**: leaking the admin key to a third-party origin
  is a meaningful security event; keeping the admin host on its own
  apex makes the boundary obvious.
- **Search-engine hygiene**: `noindex,nofollow` is set on every page
  here, but a dedicated apex means accidental discovery is even less
  likely than a `useflipped.com/admin` path.

## Hosting
GitHub Pages on this repo's main branch.  CNAME file in the repo
root tells GH which custom domain to serve.

## Adding new pages
Create the HTML file, push to main, GitHub Pages picks it up in ~1 min.
Don't add anything user-facing here — that belongs in `flipped-web`
under useflipped.com.
