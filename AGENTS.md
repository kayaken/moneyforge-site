# AGENTS.md — moneyforge-site

Shared rules for any coding agent (Claude Code, Codex) working in this repository.
Standard: AI-DEV-STD-001 v2.0, adapted (review: `docs/decisions/2026-12-09-shared-agent-standard-review.md`
in the main `moneyforge` repository).

**This repository is published as-is.** GitHub Pages serves every file at
https://moneyforgestudio.com/ (`CNAME`, `.nojekyll`). Never add secrets, private notes,
customer data, drafts or internal plans here — they would be public. Handover notes and
internal docs live in the main `moneyforge` repository.

## What this is

Static marketing site and user guide for MoneyForge: plain HTML/CSS/JS, no build step here.
- Root pages: `index.html`, `trial.html`, `features.html`, `styles.html`, `support.html`, legal pages.
- `ideas/`, `vs/`: SEO pages. `guide/`: user guide. `de/ es/ fr/ ja/ ko/ pt/ zh-cn/ zh-tw/`: translations.
- `media/`: gallery clips, pins, images. `try/`: short promo redirect pages. `sitemap.xml`, `robots.txt`.
- Several folders are **generated** by tools in the main repo (`E:\moneyforge`): `media/gallery/`
  (`tools/gallery_samples.py export`), `media/pins/` (`tools/pinterest_pins.py`), `try/`
  (`tools/promo.py shortlinks`), `guide/` (`website/guidegen`). Change the generator there, not the output here.

## Working rules

1. **One agent edits this working copy at a time.** Check `git status --short --branch` first;
   existing changes belong to someone — never discard them.
2. **Known local change:** `trial.html` has a deliberately **unpushed** edit (Mac waitlist link).
   Never stage or commit `trial.html` unless the owner says so.
3. Stage explicit files only (`git add <file> ...`), never `git add .` / `-A`. Review `git diff --cached`.
4. Never `git reset --hard`, `git clean -fd`, `git checkout -- .`, `git restore .`, force-push or rewrite history.
5. Keep the design consistent with existing pages (tokens in each page's `:root`; dark/light themes).
   New pages copy the closest existing page (e.g. `vs/autoshorts.html` for comparisons).
6. Facts on pages must be true and dated where they can change (competitor prices: "checked <date>").
   No income claims.

## Validation (Definition of Done)

- Preview locally: `python -m http.server 8798 --bind 127.0.0.1` in this folder, open the page.
- `sitemap.xml` still parses: `python -c "import xml.dom.minidom as m; m.parse('sitemap.xml')"`.
- Any inline script: `node --check` on it before committing.
- After pushing: wait for the deploy, then `curl -I https://moneyforgestudio.com/<page>` returns 200.
- Report commands actually run and their results; say "not run" when a check wasn't run.

## Approvals

- **Standing approval (owner, 2026-11-28):** agents may commit and push this repository after
  testing locally and checking the live page afterwards.
- Still ask first for: changing the trial/purchase flow or prices, removing pages, anything touching
  `CNAME`/DNS, and any edit during an owner-announced freeze.
