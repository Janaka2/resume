# Hosting: how janaka.me is actually served

Verified 2026-12-22. Written after `/tools/` appeared unstyled on `janaka2.github.io`.

## The two hosts

GitHub Pages serves this repository as a **project site**, so its canonical URL carries a path prefix:

    https://janaka2.github.io/resume/<path>

`janaka.me` is **not** a GitHub Pages custom domain. The repository has no `CNAME` file and the Pages API reports
`"cname": null`. The domain is served through **Cloudflare** (`server: cloudflare`, DNS A records 104.21.44.46 /
172.67.194.211), which proxies to the Pages origin and **prepends `/resume` to the path**:

    janaka.me/<path>  ->  janaka2.github.io/resume/<path>

Verified by probe: `janaka.me/` and `janaka2.github.io/resume/` return the hub; `janaka.me/resume/` and
`janaka2.github.io/resume/resume/` both return the CV; `janaka.me/resume/resume/` is a 404. The rewrite lives in the
Cloudflare dashboard (Worker, Transform Rule or Page Rule) — not in this repository.

## Consequence 1: always use the trailing slash

Every page references assets root-absolutely (`/assets/css/theme.css`, `/partials/site-nav.html`). Those resolve only
when the site is served at a domain root, which is true on `janaka.me` and false on `janaka2.github.io/resume/`.

A directory URL without a trailing slash is answered by Pages with a 301 to its **own** canonical URL:

    https://janaka.me/tools   ->  301  ->  https://janaka2.github.io/resume/tools/   (unstyled: every /assets/… 404s)
    https://janaka.me/tools/  ->  200  ->  stays on janaka.me                        (correct)

This affects every sub-site (`/lab`, `/products`, `/blog`, …), not one page, and has always been the case. Link and
bookmark directories **with** the trailing slash. Internal links in the repository already do.

## Consequence 2: do not just add a CNAME file

Adding a `CNAME` file (or setting the custom domain in Pages settings) makes Pages serve the site at the root of
`janaka.me` and redirect `janaka2.github.io/resume/*` to `janaka.me/*`. The Cloudflare rewrite would still prepend
`/resume`, so each request becomes a redirect back to itself — a loop — or, if the rule also rewrites the Host header,
every URL serves the wrong page. **The CNAME file alone would take the site down.** The two sides must change together.

## Option A (small, recommended): fix the trailing slash at the edge

Keep the current setup and stop the cross-host bounce where it happens, in Cloudflare: for a request whose path has no
trailing slash and no file extension, answer `301 janaka.me/<path>/` before reaching the origin. Nothing in this
repository changes, there is no certificate work and no downtime. Requires Cloudflare dashboard access.

## Option B (bigger): make janaka.me a real Pages custom domain

Removes the prefix rewrite and the whole class of problem, at the cost of a DNS and certificate migration. Order
matters; each step is verified before the next.

1. Cloudflare: note the exact rewrite rule (screenshot it), then set DNS for the apex to GitHub Pages — the four A
   records `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153` — and set the record to
   **DNS only** (grey cloud) so GitHub can verify the domain and issue the certificate.
2. Cloudflare: **delete the `/resume` path rewrite** in the same window. From here until step 4 the domain is in flux.
3. GitHub: add a `CNAME` file at the repository root containing exactly `janaka.me` (a single line, no scheme, no
   slash), or set the custom domain under Settings → Pages. Wait for "DNS check successful" and for the certificate to
   be issued, then tick **Enforce HTTPS**.
4. Verify on the live domain: `/`, `/resume/`, `/products/`, `/tools/`, `/lab/`, one blog post, one Academy page, plus
   `/sitemap.xml`, `/robots.txt`, `/feed.xml`, `/llms.txt` and `/api/public/v1/profile.json`. Check that
   `janaka2.github.io/resume/` now redirects to `janaka.me/`.
5. Optional: re-enable the Cloudflare proxy (orange cloud) with SSL mode **Full (strict)**. Re-verify step 4.

Rollback: restore the Cloudflare rewrite rule and the proxied A records, and delete the `CNAME` file. The site returns
to the state described at the top of this file.

Note for step 3: the `CNAME` file is one line.

    janaka.me

Canonical URLs in the generated files (`sitemap.xml`, JSON-LD, `llms.txt`, `api/public/v1/**`) already use
`https://janaka.me/...`, so no rebuild is needed for either option.
