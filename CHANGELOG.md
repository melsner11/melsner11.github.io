# Changelog

One line per working day, newest first, tagged with the categories it touched (**chore**, **content**, **frontend**) and linked to that day's detailed summary below. Entries are grouped under a heading for each month.

## November 2026

- **2026-11-25** · **chore, content** · Site plan rescaled from daily articles to two a month, README kept out of the published site ([details](#details-2026-11-25))
- **2026-11-24** · **content** · Future plan for the site: 6 months, 1 year and perspective ([details](#details-2026-11-24))
- **2026-11-18** · **chore, content, frontend** · Repo review and CLAUDE.md, first brandbook, brand theme on the site, sphere and logo mockups ([details](#details-2026-11-18))

---

# Detailed summaries

<a id="details-2026-11-25"></a>
## 2026-11-25

**chore**
- `_config.yml`: the exclude list now names `README.md` instead of `readme.md`, so the planning notes are no longer copied into the published site. Checked with a local build.

**content**
- `PLAN.md`: reduced the pace to 10 articles by May 2027 (two a month, each with a title and month) and about 20 by November 2027. The weekly writing schedule was removed and the unused titles kept in reserve.
- `PLAN.md`: scaled down everything that depended on daily writing: wiki pages, case studies, series, briefings, guides, shop products and targets. The 6-month home page sketch lost its filters.
- `PLAN.md`: the 14-day plan now says two articles a month instead of one every day.

**Note.** The "clearing away" idea and the draft copy are provisional until the context on what the site is about is added.

<a id="details-2026-11-24"></a>
## 2026-11-24

**content**
- `PLAN.md`: filled the future sections. They describe the site in 6 months (May 2027) and 1 year (November 2027), each with a home page sketch, menu, content, steps and targets.
- `PLAN.md`: added the perspective: the "clearing away" idea, draft copy for the main pages, a first article list, years 2 and 3, risks and open decisions.
- `About.md`: edited the notes for the About page.

**Open issues found**
- `README.md` is copied into the published site because `_config.yml` excludes `readme.md` in lower case (fixed on 2026-11-25).
- 3 of the 5 live posts have a title but no text: Kry Livi, Calrec Audio and Java versions.
- GitHub Pages can't hide paid content and isn't meant for running a shop, so another solution is needed by April 2027.

<a id="details-2026-11-18"></a>
## 2026-11-18

**chore**
- Added `CLAUDE.md` with build commands and site architecture notes.
- Added `CHANGELOG.md`, `PLAN.md` and `BRANDBOOK>md` placeholders. The misnamed `BRANDBOOK>md` was later removed in favour of `BRANDBOOK.md`.
- `_config.yml`: set `title: Blackk`, added `business: Blackk Media Ltd`, changed the description to "We inspire you." and excluded the repo docs (`CLAUDE.md`, `CHANGELOG.md`, `PLAN.md`, `BRANDBOOK.md`, …) from the build.
- Added `.claude/launch.json` (a `jekyll` dev-server config for the preview browser).
- Backed up the original `main.css`, `footer.html` and `default.html` to `.brand-backup/`, which is now in `.gitignore`.

**content**
- Added `BRANDBOOK.md` (v0.1 draft), built from the brand notes in `readme.md`. It covers mission, positioning, values, audience, the brand family (Karrot, Kiddingme, Blackk, Brandboard), name and logo rules, palette, typography, voice and tone, imagery, layout, social channels, a client-permission caveat and a pre-launch checklist.
- Drafted the vision and values in `About.md` and the next tasks in `PLAN.md`: About page first, terms and conditions, daily articles from a template.

**frontend**
- Added `assets/brand.css`, a brand layer loaded after `main.css`. It defines the palette as CSS variables, uses Space Grotesk, Inter and JetBrains Mono, and gives the site a black header and footer, white links with a gold hover, and dark code blocks and tables.
- `_layouts/default.html` now loads the Google Fonts and `brand.css`.
- `_includes/footer.html`: replaced the inline ★☆ characters with an SVG three-star mark and styled the tagline.
- Added mockups in `_mockups/`, which Jekyll ignores and which are not live:
  - `home-spheres.svg/.png`: homepage with flat, single-colour spheres packed into the bottom-right corner, covering about 18% of the screen. Parked to tweak later.
  - `logo-variants.svg/.png`: the current logo compared with four new directions (A Gears, B Rising, C Sparks, D KK). **C · Sparks** was chosen.
  - `logo-sparks.svg/.png`: four refinements of Sparks (C1 Refined, C2 Gold goal, C3 Interlocked, C4 Rising), each with lock-ups, a light-background version, small sizes and an app icon.

**Repo review.** Reviewed the whole site: a Jekyll site on GitHub Pages using the minima theme, with its own layouts, includes, legal pages and dark stylesheet. Open issues found during the review:
- The repo is named `matthias.elsner.github.io`, but `_config.yml` assumes a user-site repo named `melsner11.github.io`.
- Debug text ("This home layout is in _layouts folder." / "posts layout is in layouts folder") shows on the live site.
- `assets/main.css` collides with minima's own `assets/main.scss`.
- `_includes/disqus.html` still has the `EXAMPLE` placeholders.
- `_posts/2026-10-06.md` is empty.

**CLAUDE.md.** Documents the `bundle exec jekyll serve/build` commands and how the minima overrides work. It also covers how `menu: main` drives the nav and how `categories:` front matter (not the folder) sets post URLs. Other topics: draft/hidden-post rules, legal-page wrappers, the baseurl caveat, and the daily changelog rule.

**Planning files.** `CHANGELOG.md`, `PLAN.md` and `BRANDBOOK>md` were created empty. `BRANDBOOK>md` has a `>` where the `.` should be and probably needs renaming to `BRANDBOOK.md`.

**Open decisions.** Pick the final Sparks refinement (C2 · Gold goal is recommended) and put it on the site. Decide whether the colourful spheres become part of the brand; the brandbook's "80 % black / 5 % accent" rule currently argues against them. The brandbook still describes the old three-star logo.
