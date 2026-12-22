# CLAUDE.md

@AGENTS.md

The contract above (architecture, commands, canonical sources, discovery and WebMCP rules) applies in full. This file
adds how Claude Code works here. Detailed rules load by path from `.claude/rules/`; workflows are skills in
`.claude/skills/`; specialists are agents in `.claude/agents/`.

## Invariants: never break

1. A fact lives in one place (`content/*.json`, the page, or the CV partials). Derived files are regenerated with
   `python3 scripts/build.py`, never hand-edited, and committed with the change.
2. Every public content change is evaluated for impact on: the human page, metadata, canonical URL, internal links,
   structured data, sitemap, feed, llms.txt / public JSON, search index, WebMCP. Not all change; say which do.
3. The site works without JavaScript for reading, and without WebMCP entirely. `document.modelContext` appears only
   in `assets/js/agent/webmcp.js`.
4. No invented facts. The repository and the brand-voice skill are the authority.
5. Finish with `python3 scripts/validate-site.py` green (the Stop hook runs a fast version on changed files) and,
   for code under `assets/js/agent/` or `scripts/`, the tests.

## Which skill

| Request | Skill |
|---|---|
| Add or change a project, product, article, Academy page, profile fact, certification | `publish-content` |
| Titles, descriptions, canonical, JSON-LD, sitemap, feed, llms.txt, public JSON, crawlability | `maintain-discovery` |
| Add or change a WebMCP tool or its contract | `maintain-webmcp` (check the standard first: `standards-refresh`) |
| Substantial visual or interaction work | `modernize-ui` (page skeleton: `site-page`) |
| "Does it work?" after any change | `verify` |
| Before a push or a big merge | `release-readiness` |
| Before touching WebMCP, AI-discovery practice, Claude Code config or schema strategy | `standards-refresh` |
| "Run maintenance", "is anything getting stale?" (also runs weekly in CI) | `scheduled-maintenance` (agent `autonomous-maintainer`) |
| Hub copy change (EN + DE) | `i18n-add`, then the `i18n-translator` agent |
| New blog post / fill Academy scaffolds | `new-blog-post` / `fill-academy` |
| Coaching, market scan, weekly review, social copy | `/coach`, `/market-pulse`, `/weekly-brand-review`, `/linkedin-post` |

Copy for any page, post or prompt: load `brand-voice` first.

## When to use sub-agents

Use one when the work is self-contained, benefits from a specialist's checklist, or would flood the main context
(site-wide audits, parallel reviews). Do not delegate a CSS tweak, a one-line fix or anything you can verify with
one command. Ownership, so agents never redesign the same code in parallel:

| Agent | Owns |
|---|---|
| `janaka-maintainer` | orchestration of multi-domain changes; the final diff and summary |
| `content-guardian` | facts and the content model (`content/*.json`, CV partials, CV, DE dictionary, chatbot prompt) |
| `discovery-guardian` | metadata, canonical, JSON-LD, sitemap, feed, llms.txt, public JSON, internal links |
| `webmcp-guardian` | `assets/js/agent/`, the tool contract and its tests |
| `frontend-guardian` | layout, typography, tokens, responsiveness, motion, accessibility of the UI |
| `quality-guardian` | independent read-only review: security, accessibility, performance, regressions, links |
| `autonomous-maintainer` | unattended upkeep: drift in derived files, standards, links, time-sensitive facts (`content/watchlist.json`); fixes within policy, proposes the rest, deletes nothing |
| `brand-auditor`, `i18n-translator`, `content-writer`, `academy-curator`, `product-marketer`, `social-promoter`, `market-trend-analyst`, `success-coach` | voice, German, long-form writing, Academy, products, social, market, coaching |

Typical routing: CSS tweak → no agent. New project → `publish-content` (content + discovery) then `verify`.
New WebMCP capability → `webmcp-guardian`, then `quality-guardian` for security. Redesign → `frontend-guardian`,
then `discovery-guardian` and `quality-guardian` in parallel as reviewers. The main session resolves any
cross-domain conflict.

## Hooks and CI

- `.claude/settings.json` Stop hook → `scripts/hooks/stop-check.py`: when public files changed, asks for a rebuild if
  derived files are untouched and runs `validate-site.py --changed`. It never edits and steps aside after one block.
- CI (`.github/workflows/site-checks.yml`) runs `build.py --check`, `validate-site.py` and both test suites on every
  push and PR. Agents may forget; CI does not.
- No API keys anywhere. `.github/workflows/maintenance-radar.yml` (no AI) runs the staleness scan and checks every
  Monday and keeps one `maintenance` issue up to date. The AI part, `bash scripts/run-maintenance.sh [--pr]`, runs the
  `autonomous-maintainer` agent with the local Claude Code login in a throwaway worktree of `origin/main`; the script
  blocks deletions and workflow edits, re-runs every check and commits to a `maintenance/*` branch (optionally a PR,
  draft if facts changed or a check failed). It never touches the working tree or `main`.

## Pending work (handover, 2026-09-25)

State: commit `4b22b92` on `main` shipped the platform (canonical content, discovery files, JSON-LD, WebMCP,
validator, tests, CI, guardian agents, autonomous maintenance). Site checks and Pages deploy are green; the maintenance
radar ran once and opened issue #18. Start a new session with `git pull`, then `npm run check`. Tick items off here
when done, and delete this section once it is empty.

Needs Janaka (manual, outside the repo):
- [ ] Google Search Console: verify janaka.me, submit `https://janaka.me/sitemap.xml`, URL-inspect `/`, `/resume/`,
      `/products/`, `/lab/assetcare/`, one post, one Academy page; check that an alias such as
      `/academy/modules/2026/FSE/awk-sed-mastery.html` resolves to its `FSE/Linux/` canonical. Checklist:
      `docs/ai/discovery.md`.
- [ ] WebMCP origin trial (optional, trial ends 2026-11-16): register at developer.chrome.com/origintrials and paste
      the token into `WEBMCP_OT_TOKEN` in `assets/js/includes.js`, or leave WebMCP flag-only. `docs/ai/webmcp.md`.
- [ ] Review `academy/modules/2026/FSE/modenizeJava.html`: it asks visitors for their own Gemini API key; decide
      whether to keep the feature, and if so say where the key is stored.
- [ ] Answer watchlist `cert-architect-exam` (status of "Claude Certified Architect – Professional") by 2026-12-31.
- [ ] Approve the "22+" → "23+ years" update across all copies before 2027-05-01 (watchlist `experience-years`).

Proposals from the maintenance runs (reports/maintenance-2026-09-25.md, issue #18):
- [ ] GitHub Actions majors: the maintenance run reported v7 of `actions/checkout`, `setup-python`, `setup-node`
      (workflows pin v4/v5/v4). Verify on the release pages first, then bump in `site-checks.yml`,
      `maintenance-radar.yml`, `daily_learning_generator.yml`, `daily_update.yml`, and set `checked` on watchlist
      `github-actions-versions`. That closes issue #18.
- [ ] Shorten 8 meta descriptions to about 160 chars (validator WARN): `resume/index.html` (202),
      `lab/assetcare/index.html` (257), `blog/posts/assetcare-idea-to-production.html` (257),
      `academy/assetcare/index.html` (267), `academy/production-ready-spring-angular/index.html` (335, generated:
      fix `docs/academy/ARTICLE.md` in the blueprint repo), `academy/modules/2026/FSE/claude-code-configuration.html`
      (387, generated: `scripts/generators/content/claude-code-configuration.md`), `mcp-end-to-end.html` (263) and
      `mcp-primitives-lab.html` (295, generated: `scripts/generators/gen-mcp-page.py` / `gen-mcp-lab-page.py`).
      Wording is Janaka's call (brand-voice), then `python3 scripts/build.py`.
- [ ] Optional: `<link rel="describedby" href="/llms.txt">` in page heads (llms.txt v2 suggestion); `dateModified`
      on the ProfilePage node in `scripts/gen-structured-data.py`.
- [ ] Four external links return 403 (bot-blocking, not gone): dl.acm.org, medium.com, lyzr.ai, scientific.net
      pages. Check by hand; replace only if actually dead.

Not yet verified:
- [ ] Real-browser WebMCP test: headless Chromium in WSL lacks `libnspr4`. Test in desktop Chrome with
      `chrome://flags/#enable-webmcp-testing`, `python3 -m http.server 8000`, then `window.__jpWebMCP.tools` on `/`,
      `/products/` and a blog post.
- [ ] First scheduled `--pr` run of `scripts/run-maintenance.sh` (the Windows task, Monday 2026-09-28 09:00) and
      that it opens a PR correctly. The local run without `--pr` already worked.

Machine-specific (exists only on the original Windows/WSL PC, not in git):
- Windows Task Scheduler task "janaka.me maintenance" (Mondays 09:00) → `wsl.exe -d Ubuntu -e bash -lc
  /home/janaka/.local/bin/janaka-maintenance` (wrapper that runs `scripts/run-maintenance.sh --pr`; logs in
  `~/.cache/janaka-maintenance/`). To move the schedule to another PC, recreate the wrapper and the task there (see
  "Autonomous maintenance" in `docs/maintenance/claude-code.md`) and remove it on the old one with
  `Unregister-ScheduledTask -TaskName "janaka.me maintenance"`, so the two machines don't both run it.
- Local branch `maintenance/2026-09-25-1530` (a test run; it only touches the report) and untracked `reports/audit/`
  (old audit scratch files). Neither was pushed; both are safe to delete.
- Repo config `core.autocrlf=true` (needed only on Windows checkouts used from WSL).

## Repo specifics worth knowing

- janaka.me is **not** a Pages custom domain: Cloudflare proxies it to `janaka2.github.io/resume/` and prepends
  `/resume` to the path. So a directory URL needs its trailing slash (`janaka.me/tools/`, not `/tools`), or Pages
  301s it to the github.io host, where every root-absolute `/assets/…` 404s and the page renders unstyled. Never
  add a `CNAME` file on its own: it would loop against the Cloudflare rewrite. Runbook:
  `docs/architecture/hosting.md`.
- Publish with `git push origin HEAD:main` after `git pull --rebase origin main`. This checkout was made by Windows
  git: keep `core.autocrlf=true` in the repo config or WSL git shows every file as modified.
- Hub behaviours (`assets/js/main.js`): the chat iframe in `partials/chat-popup.html` uses `data-src` and loads on
  first open; `toggleWorkHistory`, `showWorkHistory`, `openChatPopup`, `closeChatPopup` stay on `window` for inline
  `onclick`.
- Theme: `localStorage["jp-theme"]` = `light` | `dark`, default from the OS; copy the pre-paint `<script>` verbatim.
- `chatbot/` is a separate Gradio app on the Hugging Face Space `janaka2-claritybot.hf.space` (embedded in the chat
  modal). Reads `OPENAI_API_KEY`, `ADMIN_PASSWORD`, `RESUME_SOURCE_URL`, `PUSHOVER_*`, `SYSTEM_PROMPT` from `.env`.
  There is no deploy or weekly-review workflow in this repo; the Space is updated separately.
- Credentials: a new certificate PDF goes in `assets/certificates/`, a card in `partials/certifications.html`, a line
  in `resume/index.html`, any new `data-i18n` key in `assets/js/i18n.js`; then `scripts/build.py` (the hub inlines
  it and `api/public/v1/profile.json` picks it up).
- AssetCare (assetcare.janaka.me) is the live reference application. Since 2026-09-30 its full source is private
  (`Janaka2/assetcare-core`, proprietary licence; v1.0.0 and earlier were Apache-2.0); the old public URL
  `Janaka2/spring-angular-production-blueprint` is a view-only showcase (README, architecture docs, ADRs, a few
  excerpts, `ACCESS.md`). Never call AssetCare open source or tell readers to clone it; say "source on request" and
  link only showcase paths that exist. Local clone of the private repo is unchanged:
  `C:\data\dev\claude code\crud\spring-angular-production-blueprint`. Facts live in
  `content/projects.json` and the brand-voice skill; the observability stack is an optional profile and must never be
  described as running in production. Surfaces: `partials/featured-build.html`, `lab/assetcare/`,
  `blog/posts/assetcare-idea-to-production.html`, `academy/assetcare/`, sections of `/products/`, `/ai/`, `/lab/`,
  `/academy/`, and `assets/og/assetcare.png` (`python3 scripts/gen-og-image.py assetcare`).
- BlitzMath (bm.janaka.me; private repo `Janaka2/blitzmath`, local clone `~/dev/BlitzMath`) and MP3 Alarm Clock
  (public repo `Janaka2/mp3-alarm-clock`, MIT) were added on 2026-10-01 as kinds `app` and `open-source-tool` in
  `content/projects.json`: neither is in the for-sale catalogue, and AssetCare stays the lead project everywhere.
  Surfaces: `/products/#blitzmath` (section `#new`), `/lab/#shipped`, `blog/posts/blitzmath-realtime-classroom-game.html`,
  the hub row "New in autumn 2026" in `partials/side-projects.html`, `resume/index.html#reference`, one bullet in
  `cv/print/index.html`, `chatbot/config.py`. Facts: the brand-voice skill and BlitzMath's `docs/STATUS.md`.
- `tools/` is Janaka's private workbench: self-contained single-file HTML tools for personal use. `tools/index.html`
  lists them (hand-written cards, client-side filter). It is deliberately invisible: `noindex, nofollow`,
  `Disallow: /tools/` in `robots.txt`, `^tools/` in `content/site.json` `exclude`, no entry in `partials/site-nav.html`,
  and nothing in the sitemap, feed, llms.txt, public JSON or WebMCP. A new tool = drop a kebab-case `.html` file in
  `tools/` and add one `<article class="card item">` to `tools/index.html` with `data-keywords`; a tool hosted elsewhere (e.g. Clear
  Mind, cm.janaka.me) gets the same card with external links instead of a local file. Never add these tools
  to `content/projects.json` or the products/lab pages — they are not published work.
- Daily Academy workflows (`.github/workflows/daily_*.yml`) are off on schedule since 2026-09-15 (they published
  empty placeholders) and run only on `workflow_dispatch`; their templates are inline Python, so update them when the
  shared page chrome changes. Scaffold pages carry `noindex` and are excluded from every derived output.

### Generated Academy pages (edit the source, rerun the script, never the HTML)

| Page | Source | Generator |
|---|---|---|
| `academy/modules/2026/FSE/mcp-end-to-end.html` | `ai/mcp-momentum-planner/` | `scripts/generators/gen-mcp-page.py` |
| `academy/modules/2026/FSE/mcp-primitives-lab.html` | `ai/mcp-primitives-lab/` | `scripts/generators/gen-mcp-lab-page.py` |
| `academy/production-ready-spring-angular/index.html` | `docs/academy/ARTICLE.md` in the private AssetCare repo (local clone `../crud/spring-angular-production-blueprint`) | `scripts/generators/gen-production-page.py` |
| `academy/modules/2026/FSE/claude-code-configuration.html` | `scripts/generators/content/claude-code-configuration.md` | `scripts/generators/gen-claude-config-page.py` |

These generators rewrite the whole page, so run `python3 scripts/build.py` afterwards to restore its JSON-LD block.
The last two use `scripts/generators/md2academy.py` (dialect in its docstring: `<!-- eyebrow: … -->`,
`<!-- lede -->`, `> **Label**` callouts, ```` ```flow ```` diagrams ≤ 110 columns, `::: quiz` and `::: fold`).
New study guides: a `.md` under `scripts/generators/content/` plus a ten-line config script.

`goals/vision.md` holds the personal vision the `success-coach` agent reads. `reports/` holds dated audit reports.
