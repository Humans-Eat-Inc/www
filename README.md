# www.humans-eat.com

The company website of Humans Eat, Inc. Plain HTML and CSS, no build step. Served by GitHub Pages from the root of the `main` branch.

## Files

- `index.html`: the one page (what the company is, Saffron Sifu, creators, contact)
- `privacy.html`: privacy note for this website only
- `404.html`: shown by GitHub Pages for a missing page
- `style.css`: all styling
- `logo.png`: the company logo as supplied (1254 px, 3.3 MB; not used by the pages)
- `logo-880.jpg`, `logo-180.png`, `logo-1200.jpg`: web copies made from it (home page, header and icon, link previews). Remake them with `sips` if `logo.png` changes
- `CNAME`: tells GitHub Pages the site's address is `www.humans-eat.com`

The Saffron Sifu logo in the product section loads from `https://media.saffronsifu.app/brand/v2/`.

## Publishing on GitHub Pages

1. Create a repository (public, or private on a paid plan) and push this folder to `main`.
2. Repository Settings › Pages: source "Deploy from a branch", branch `main`, folder `/ (root)`.
3. At the domain registrar, add DNS records for humans-eat.com:
   - `www` CNAME → `<github-user-or-org>.github.io`
   - apex `@` A records → 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
     (so humans-eat.com without www redirects to www)
4. Settings › Pages: confirm the custom domain reads `www.humans-eat.com`, wait for the DNS check, then tick "Enforce HTTPS".

Check the four A-record addresses against GitHub's current documentation before entering them.

## Before publishing: confirm

- A way to contact the company. The pages carry NO email address on purpose (owner 2026-12-12: not public). Decide between a contact form and a role address before or soon after publishing.
- The Saffron Sifu privacy policy is reachable from saffronsifu.app (the privacy page here points to it).
