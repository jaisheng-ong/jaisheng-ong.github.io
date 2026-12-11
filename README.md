# Ong Jai Sheng — Portfolio

Personal portfolio of a Computer Science student at the University of Cincinnati working on machine learning, knowledge graphs and AI engineering.

**Live site:** [jaisheng-ong.github.io](https://jaisheng-ong.github.io/)

- LinkedIn: [linkedin.com/in/jaisheng-ong](https://linkedin.com/in/jaisheng-ong)
- GitHub: [github.com/jaisheng-ong](https://github.com/jaisheng-ong)
- Email: [ongjs@mail.uc.edu](mailto:ongjs@mail.uc.edu)
- Resume: [jaisheng-ong-resume](https://github.com/jaisheng-ong/jaisheng-ong-resume/blob/main/Ong_JaiSheng_Resume2027.pdf)

---

## Tech stack

| Layer | Details |
|---|---|
| Framework | Vue 3 (Composition API) + Vite |
| Styling | Bootstrap 5 + SCSS. Colors and font are set in `src/scss/_variables.scss` |
| Font | IBM Plex Sans (Google Fonts) |
| Icons | Font Awesome |
| Analytics | Google Analytics (gtag.js) |
| Hosting | GitHub Pages, deployed by GitHub Actions to the `gh-pages` branch |

## Editing content

All content is JSON in `public/data/`. No code changes are needed.

| File | What it controls |
|---|---|
| `profile.json` | Name, role, photo, contact links, resume PDF link |
| `sections.json` | Section order, titles and nav labels |
| `categories.json` | Mobile bottom-tab groups |
| `sections/cover.json` | About / intro text |
| `sections/experience.json` | Work timeline (Siemens, MCUT, Aubot) |
| `sections/education.json` | UC and Cincinnati State |
| `sections/portfolio.json` | Project cards. The `description` HTML is the case study shown in the modal |
| `sections/skills.json` | Capabilities |
| `sections/achievements.json` | Certifications and languages |
| `sections/contact.json` | Contact options shown in the Contact section |
| `strings.json` | UI labels |

Notes:
- Dates use `{"year": 2026, "month": 0}`, and **months are 0-indexed** (0 = January). Use `{"string": "now"}` for "Present".
- Images go in `public/images/` (`pictures/`, `places/` for logos, `portfolio/` for project icons). The resume is `public/pdf/resume.pdf`. Copy it from the resume repo whenever the resume changes.
- Keep wording consistent with the resume (see `../AGENTS.md`).

## Local development

```bash
npm install
npm run dev       # dev server with hot reload
npm run build     # production build into dist/
npm run preview   # serve the built site at http://localhost:4173/
```

To skip the loading animation while editing, set `preloaderEnabled` to `false` in `public/data/settings.json`.

## Deployment

Every push to `main` runs `.github/workflows/deploy.yml`, which builds the site and publishes `dist/` to the `gh-pages` branch. In the repo settings, GitHub Pages must be set to serve from the **`gh-pages` branch**.

Earlier static-HTML versions are kept in git history and under the `v1-sidebar` tag.

## Credits

Built on the Vue Resume Template by Ryan Balieiro ([github.com/ryanbalieiro/vue-resume-template](https://github.com/ryanbalieiro/vue-resume-template)), released under the MIT license. See [`LICENSE`](LICENSE). The license covers the code; personal content (text, photo, resume) is © Jaisheng Ong.
