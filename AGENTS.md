# AGENTS.md: maintaining this portfolio

Guidance for AI agents (and humans) editing `jaisheng-ong-portfolio`. Also read `../AGENTS.md`, the resume and portfolio wording guide. Its rules on bolding, verbs and "no invented metrics" apply here.

## What this is

- A Vue 3 + Vite + Bootstrap 5 site built on Ryan Balieiro's [vue-resume-template](https://github.com/ryanbalieiro/vue-resume-template) (MIT). The untouched upstream copy is in `../reference/vue-resume-template/`. **Don't edit the reference copy.**
- **All content is JSON in `public/data/`.** Most requests ("change my bio", "add a project") are JSON edits only. No Vue code is needed.
- Deployed by `.github/workflows/deploy.yml`: a push to `main` builds `dist/` and publishes it to the `gh-pages` branch. GitHub Pages serves from `gh-pages`.

## Preview: the most common confusion

| Command | Serves | Picks up edits? |
|---|---|---|
| `npm run dev` | source files (`public/`, `src/`) | **Yes.** Refresh the browser. JSON in `public/` has no hot reload, so a manual refresh is needed. |
| `npm run preview` (port 4173) | the built `dist/` folder | **No.** Run `npm run build` first, then refresh. |

If the user says "I changed X but the preview didn't update", check which server is running (`netstat -ano | grep LISTENING | grep -E ':(4173|5173)'`). Port 4173 means preview, so rebuild. Also check that the JSON still parses (see Verification).

Local URL: `http://localhost:<port>/`. The site is served from the domain root (`base: '/'` in `vite.config.js`) because the GitHub repo is named `jaisheng-ong.github.io`, which is a user site.

## Where content lives

| File | Controls |
|---|---|
| `public/data/profile.json` | Sidebar name ("Jaisheng Ong"), role ("CS · AI/ML"), photo, contact options, resume link |
| `public/data/sections.json` | Section order, titles, nav labels. `*word*` renders in the accent color |
| `public/data/categories.json` | Mobile bottom-tab groups |
| `public/data/sections/cover.json` | About text |
| `public/data/sections/experience.json` | Work timeline |
| `public/data/sections/education.json` | Education timeline |
| `public/data/sections/portfolio.json` | Project cards. `description` HTML is the case study shown in the modal |
| `public/data/sections/skills.json` | Capabilities groups |
| `public/data/sections/achievements.json` | Certifications and languages (with flags) |
| `public/data/sections/contact.json` | Contact section |
| `public/data/strings.json` | UI labels, plus custom date strings (e.g. `expected_graduation`) |
| `public/data/settings.json` | Preloader on/off, languages (English only) |
| `public/images/…` | `pictures/` photo · `places/` org logos · `portfolio/` project icons · `flags/` · `icons/tomato.svg` |
| `public/pdf/resume.pdf` | Copy of `../jaisheng-ong-resume/Ong_JaiSheng_Resume2027.pdf`. Re-copy it whenever the resume changes |

## Data gotchas

- **Months are 0-indexed**: `{"year": 2026, "month": 0}` is January 2026. Use `{"string": "now"}` for "Present", or `{"string": "<key>"}` for a custom label defined in `strings.json`.
- **English only.** Don't add `es`/`fr`/`zh` locale blocks back.
- A missing locale key renders as the literal text `locales.<key>`. Remove a field properly instead of leaving it empty.
- Portfolio filter tabs are generated from each item's `category` plus a matching `category_<id>` label in the article's `locales`. Tab order follows item order.
- Items sort by `id` (see each article's `order_items_by` / `order_items_sort`). Reorder by changing ids, not array position.
- Image and PDF paths are relative (`images/...`, `/pdf/...`). The app resolves them against the base path, so don't hard-code a base path.

## Content rules (from the owner's feedback)

- **Facts must trace to the resume** (`../jaisheng-ong-resume/Ong_JaiSheng_Resume2027.tex`) or to notes the owner supplied. Never invent metrics, research interests, publications or expertise. If the resume and the site disagree, ask; don't pick one silently.
- **Avoid recency bias.** The site must not read as if one internship (Siemens) defines the whole career. The owner positions themselves as exploring several areas (AI/ML, software engineering, data systems, MBSE), with a particular interest in **training models on data and seeing what they can do**, and possible links to systems engineering.
- **About section** (`cover.json`) uses a **Now / Before / Next** structure: current self, past experience, direction. Keep it short and lightweight. Detail belongs in Experience and Projects.
- **Tone:** objective and evidence-driven. No "passionate about", "highly motivated", "expert" or similar. Frame breadth as intentional ("My work spans…", "I am exploring several directions…"), never as "still searching".
- **Name:** displayed as "Jaisheng Ong". Nickname "Jay" (About title: "Hey, I'm *Jay*!").
- Portfolio entries expand the resume's dense phrasing into readable bullets, with `<strong>` on technical nouns and metrics and tags as chips (see `../AGENTS.md` §6).
- **The owner edits the JSON by hand too.** Treat on-disk content as current. Don't revert manual edits; ask if one looks wrong.

## Local changes to the template code

Keep these if you ever pull upstream template updates:
- `src/scss/_variables.scss`: colors from the previous site (`$primary #0e7490`, background `#f7f7f4`, ink/nav `#14171c`, loader `#0b0d10`), and the IBM Plex Sans font (loaded in `index.html`).
- `src/vue/components/loaders/Loader.vue`: the preloader icon is `images/icons/tomato.svg`, which is also the favicon in `index.html`.
- `src/vue/components/navigation/sidebar/NavSidebar.vue` + `NavSidebarFooter.vue`: the sidebar footer line comes from `profile.json` → `locales.en.credits` (currently "© 2026 Jaisheng Ong") and is hidden if that key is removed. The template credit lives in `README.md` → Credits and in `LICENSE` (MIT, Ryan Balieiro's notice). Keep both, and bump the © year when it changes.
- `index.html`: title, meta description, Google Analytics (`G-J62L4X7MQD`), fonts.
- **One section at a time on desktop:** `public/data/settings.json` → `"desktopOneSectionAtATime": true`. This is read in `src/models/Settings.js` and applied in `src/vue/stack/LocationManager.vue` (`_onViewportChanged`). Set it to `false` to restore the template's single scrolling page. Each section has its own URL hash (`#experience`, `#projects`…). `NavigationWrapper.vue` hides the in-page section pills on desktop because the sidebar already lists every section.
- `src/vue/components/widgets/FilterTabs.vue`: project filter tabs use `flex: 1 1 0; min-width: 0`, so any number of categories shares the row. The template's `min-width: 25%` cut off a 5th tab.
- **Light / dark mode:** content-area colors are CSS custom properties (`--theme-*`), not fixed SCSS colors. Both palettes live in `$theme-light` / `$theme-dark` in `src/scss/_variables.scss` and are emitted in `src/scss/_layout.scss`, which also holds the few dark-only overrides (links, social buttons, light tile behind image project icons). `$default-section-background`, `$text-default-color` and `$light-1..7` now hold `var(...)`, so **SCSS color functions can't be applied to them** (`lighten(var(...))` fails the build). If you need a new shade, add a key to both maps and use `var(--theme-<key>)`. The toggle is `src/vue/components/widgets/ThemeToggle.vue` (sidebar footer and mobile header). The inline script at the top of `index.html` applies the saved choice (`localStorage.theme`), or the OS setting, before first paint. The sidebar and loader stay dark in both themes.
- **Optional gauntlet cursor:** `src/vue/components/widgets/CursorToggle.vue` (sidebar footer, next to the theme toggle) sets `data-cursor="gauntlet"` on `<html>` and saves `localStorage.cursor`. It's off by default, and the index.html inline script restores it. The CSS is at the end of `src/scss/_layout.scss`, mouse devices only. The images are `public/images/cursors/gauntlet.png` (used first) and `gauntlet.cur` (fallback): 32×32 with the hotspot at (0, 0). The owner supplied the `.cur` file, which is Riot's League of Legends cursor art, and it passed a byte-level check (valid single-image cursor, no trailing data). Don't swap in other downloaded cursor files without the same check. The CSS URL uses `/images/...` and assumes `base: '/'`.
- `src/vue/stack/Resume.vue`: **removed** the upstream `onMounted` hook that POSTed every page view (with the site URL) to `admin.ryanbalieiro.com`. Google Analytics is the only analytics. Don't re-add third-party beacons.

## Verification before handing back

```bash
# 1. All JSON parses
for f in public/data/*.json public/data/sections/*.json; do python -c "import json,sys;json.load(open(sys.argv[1],encoding='utf-8'))" "$f" || echo "BROKEN: $f"; done
# 2. Build succeeds
npm run build
# 3. No template leftovers
grep -riE "Roy Sheppard|ryansandbox|\"(es|fr|zh)\":" public/ && echo "leftovers found"
```

To check the site visually: headless Edge is blocked by IT policy, but headless Chrome works:
`"/c/Program Files/Google/Chrome/Application/chrome.exe" --headless=new --screenshot=<out.png> --window-size=1440,1000 --virtual-time-budget=10000 <url>`. Use `--dump-dom` to confirm off-screen sections rendered. Headless screenshots can't scroll or click, so ask the owner to check the modals and filters by hand.

## Committing

Don't commit or push unless asked. The owner uses the global `/ship` skill. `dist/` and `node_modules/` are git-ignored.

## Settled facts

- **Cincinnati State:** the owner **attended** the A.A.S. program in Software Engineering Technology (Aug 2022 – May 2024) and transferred to UC for the B.S. **without completing the associate degree.** Always write "attended", never "completed" or "graduated".
