# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A single-page static marketing site for **Itacaré Ecolodge** (a guesthouse in Bahia, Brazil), in Portuguese. Hosted on GitHub Pages at the domain in `CNAME` (`www.itacareecolodge.com.br`) — pushing to `main` deploys. There is no build step, no package manager, no CI: the browser loads `index.html`, `assets/css/main.css`, and the `assets/js/*.js` files directly.

The site is built on the **Helios** template by HTML5 UP (CCA 3.0). The original template ships `index.html`, `left-sidebar.html`, `no-sidebar.html`, and `right-sidebar.html` — only `index.html` is the live site; the other three are unused template variants kept for reference. `html5up-helios.zip` is the original distribution.

## Editing workflow

- Edit `index.html` directly for content/structure changes. All sections (`#banner`, `#itacare`, `#features`/`#chales`, `#como-chegar`, the `.partner-strip` linking to `parceiros/`, footer) live in this single file. A `#reservas` section is commented out; it is not live.
- Styling: `assets/css/main.css` is the file the browser actually loads. A matching `assets/sass/main.scss` exists but **there is no SASS compile step configured in this repo** — if you edit the SCSS, you must compile it to `main.css` yourself (e.g. `sass assets/sass/main.scss assets/css/main.css`) or edit `main.css` directly. Pick one and stay consistent within a change; do not let the two drift silently.
- JS is jQuery + the template's helpers (`breakpoints`, `browser`, `dropotron`, `scrolly`, `scrollex`). Site-specific behavior lives in `assets/js/main.js`. The script tag order in `index.html` matters — jQuery and `util.js` must load before `main.js`.
- Images go in `/images/`. The hero/section images are referenced by relative path from `index.html` (e.g. `images/tiny-house-1.jpg`). `images/preview-image.jpg` is the Open Graph preview — update it if you change the hero look.

## Booking / external integrations

The "Reservas" CTAs in the header and nav point to a Stays.net hotsite, Airbnb, and Booking.com.
Each of these URLs appears in several places in `index.html`: the header CTAs, the nav (Stays only), and the schema.org JSON-LD `sameAs` list in `<head>`.
Footer contacts use `wa.me/5573999429945` (WhatsApp) and `instagram.com/itacareecolodge`; the same phone number is the JSON-LD `telephone`.
They are also repeated in `observacao-de-aves/index.html` and `parceiros/_src/build.py`, so when any of them change, grep the whole repo and update every occurrence (then rebuild `parceiros/`).

## Working with non-technical collaborators

People on the marketing team edit this repo with an AI assistant and may not know git or HTML; `README.md` is the short guide written for them and `PRIMEIROS-PASSOS.md` covers their one-time setup (git, GitHub CLI login, clone); they work from an AI CLI (Gemini CLI or Claude Code), so you run git for them.
When helping them:
- Talk in plain pt-BR and explain what changed in terms of what visitors will see, not code.
- Before editing, run `git pull` so they start from the latest `origin/main`; if the working tree has changes you did not make, stop and ask before touching them.
- They commit straight to `main`, which publishes within minutes, so never commit or push until they have tested the change and explicitly said to publish.
- If `git push` fails for lack of credentials, ask them to run `gh auth login` themselves (it is interactive) instead of trying to configure authentication.
- Keep each commit to one focused change, so a single `git revert` undoes it cleanly if something breaks.
- If you can open a browser, serve the site locally and show screenshots at desktop and mobile widths, and check nothing else on the page shifted.
- If you cannot, say so plainly and walk them through the manual test in `README.md` instead of claiming the change works.
- After pushing, remind them to check the live site on desktop and phone, and offer to revert if anything looks wrong.
- Compress new photos (under about 300 KB, at most about 2000 px wide) and use lowercase file names without spaces or accents.
- If a request would touch `CNAME`, `assets/js/`, the generated `parceiros/*/index.html` files or the unused template files, stop and explain why instead of editing them.

## Partner landing (`parceiros/`)

B2B landing for travel agencies, served at `/parceiros/` (PT) plus `/parceiros/en/`, `/parceiros/es/` and `/parceiros/de/`.
The four `index.html` files are generated: edit `parceiros/_src/template.html` (markup) or `parceiros/_src/strings.py` (copy per language), then run `python3 parceiros/_src/build.py` and commit the generated HTML.
Never hand-edit the generated `index.html` files; the next build overwrites them.
`_src/` is not published because GitHub Pages (Jekyll) skips folders starting with `_`.
Styles live in `parceiros/parceiros.css`, and the page uses no JS.
The downloadable presentations are in `parceiros/apresentacao/`, one PDF per language.
When one is replaced, keep the file name and compress it, since each version stays in git history forever.
New pages must also be added to `sitemap.xml`.

## Birdwatching landing (`observacao-de-aves/`)

Birdwatching page served at `/observacao-de-aves/`.
It is published but not linked from the main site or listed in `sitemap.xml` while the Ecolodge team reviews it.
It is plain hand-written HTML (`index.html`) and CSS (`aves.css`) with no build step and no JS.
It started as a Tailwind/Gemini draft from the Ecolodge team that was rewritten without Tailwind, so when the team sends a new version, port the content changes into this markup instead of dropping their file in.
Bird photos in `observacao-de-aves/images/aves/` come from Wikimedia Commons or iNaturalist (CC-licensed only, never photos from news sites or other businesses), are self-hosted at most 720 px on the long side, and are credited in the footer; keep the credits in sync when a photo changes.
Team drafts edited outside the repo may carry a `<base href>` pointing at the live site (which makes local tests load production files) and an inline `<style>` block: drop the former and move the latter into `aves.css`.
The Margaretta's hermit card uses a Great-billed Hermit photo from Acre as a placeholder until the team sends a photo of the Bahia population.
Species names follow the eBird pt-BR taxonomy, and each "Ver ficha no eBird" link uses the eBird species code for that scientific name.
When it is approved, add `<li><a href="observacao-de-aves/">Observação de Aves</a></li>` to `#nav` in `index.html` (before "Reservas") and add the URL to `sitemap.xml`.
With 7 items the nav wraps to two rows between 737px and about 860px, so in both `main.scss` and `main.css` also change the narrower `#nav > ul > li` rule to `font-size: 0.9em`, `margin-left`/`margin-right: 0.15em` and `padding-left`/`padding-right: 0.45em`, and add a narrow-only (841-960px) rule with `margin-left`/`margin-right: 0.35em` and `padding-left`/`padding-right: 0.6em` (only the horizontal sides: the template relies on the negative top margin).
Then check that the nav stays on one row from 737px to 1680px.

## Local preview

No dev server is configured. Open `index.html` in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`) — needed if you want relative paths and Open Graph tags to behave like production.

## Conventions worth preserving

- Page copy is **Portuguese (pt-BR)** — match tone/register when adding content.
- The `body.is-preload` class is removed by `main.js` after load to trigger fade-ins; don't strip it from the markup.
- If a `temp/` directory exists, it holds untracked scratch files - don't commit it or reference anything from it in the site.
