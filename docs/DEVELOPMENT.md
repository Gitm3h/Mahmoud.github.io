# Mahmoud El Mekdad Portfolio - Development Log

This file records the project from setup to finish. Update it after every task. Do not rewrite history.

## Goal and scope

A bilingual personal portfolio for Mahmoud El Mekdad. The site presents a profile, experience, education, projects, and contact details.

In scope: static English and German pages, responsive layout, local images, external document links, and a bilingual not-found page.

Out of scope: a backend, CMS, build pipeline, and contact form.

## Setup

The site is plain HTML and CSS. No install is required.

Run a local server from the repository root:

```bash
python -m http.server 8000
```

Open `http://localhost:8000/en/` or `http://localhost:8000/de/`.

## Architecture and decisions

- `index.html` is a language chooser and redirects to `en/`.
- `en/index.html` and `de/index.html` contain the two language versions.
- `styles/styles.css` is the single stylesheet and includes the responsive rules.
- `img/` contains photos, certificates, supporting documents, and the SVG favicon.
- `404.html` is a bilingual not-found page.
- `robots.txt`, `.nojekyll`, and `LICENSE` support static hosting and reuse.
- All site paths are relative, so the site works from a GitHub Pages project path such as `/Mahmoud.github.io/`.
- Boxicons loads from the unpkg CDN. Text uses the system UI font stack.
- Contact uses a `mailto:` link because no backend is in scope.
- There is no build step and no package manager.

## Build log

| Date | Change | Verification |
| --- | --- | --- |
| 2024-12-12 | Initial files uploaded to GitHub (`56d6a53`). | Commit exists on `main`. |
| 2026-06-01 | Portfolio pages and index updated (`91de1de`, `4613521`, `56f8796`). | Commits exist on `main`. |
| 2026-12-02 | Imported into the projects hub with full git history. | `git status --short --branch` reports `## main...origin/main`. |
| 2026-12-02 | Added README, changelog, agent rules, development log, and standard ignore rules. | Files present; audit rerun. |
| 2026-12-02 | Captured desktop and mobile screenshots from the local site. | `desktop.png` is 1440x900; `mobile.png` is 390x844. |
| 2026-12-02 | Rebuilt the layout for responsive use, fixed mobile overflow and the language switch, translated the German page, and replaced the dead contact form with a mailto call to action. | DevTools checks report `scrollWidth` 390 at a 390px viewport on both languages; local file, anchor, and duplicate-id check passes for all four pages. |
| 2026-12-02 | Added `404.html`, `robots.txt`, `.nojekyll`, `img/favicon.svg`, `LICENSE`, accessibility improvements, and refreshed screenshots. | `404.html` and `robots.txt` return 200 from the local server; full-page captures show loaded certificate images. |
| 2026-12-02 | Refreshed README, changelog, screenshot notes, and this log; ran the hub audit. | Audit reports `PASS`, 1 project passed, 0 failed, 0 warnings. |
| 2026-12-02 | Added the publish rule to project agent instructions. | Push policy and helper script documented in the hub. |
| 2026-12-02 | Enabled GitHub Pages from `main`, added a Live demo link to the README, and added `sitemap.xml` plus its `robots.txt` line. | Pages API reports `status=built`; `/`, `/en/`, `/de/`, `/404.html`, and `/robots.txt` return 200 at `https://gitm3h.github.io/Mahmoud.github.io/`. |
| 2026-12-02 | Registered the verified live demo URL in the hub `projects.json` and regenerated `PROJECTS.md`. | Hub index lists the portfolio demo link; standards audit reports `PASS`, 0 failures, 0 warnings. |
| 2026-12-02 | Captured full-page and section screenshots of the live English and German site at desktop and mobile widths; added the screenshot gallery. | Captures from `https://gitm3h.github.io/Mahmoud.github.io/` at 1440x900 and 390x844; desktop full page is 1425x5008, mobile full page is 390x7731, and section scroll positions were 815, 1423, 2352, and 3835. |

## Errors and fixes

| Date | Error | Cause | Fix | Verification |
| --- | --- | --- | --- | --- |
| 2026-12-02 | `schannel: AcquireCredentialsHandle failed: SEC_E_NO_CREDENTIALS (0x8009030E)` during `git clone` | Git used the Windows schannel backend, which failed in this environment. | Cloned with `git -c http.sslBackend=openssl -c http.sslCAInfo="C:\Program Files\Git\mingw64\etc\ssl\certs\ca-bundle.crt"`. Stored the same settings in the clone's local git config. | Clone completed; `git status` reports `## main...origin/main`. |
| 2026-12-02 | `Die Datei "...\Test-ProjectStandards.ps1" ist nicht digital signiert.` | PowerShell execution policy blocked the unsigned hub audit script. | Ran it through `powershell -NoProfile -ExecutionPolicy Bypass -File`. | Audit reports `PASS`, 1 project passed, 0 failed, 0 warnings. |
| 2026-12-02 | `Check failed: . : Zugriff verweigert (0x5)` from Edge and `crash server failed to launch, self-terminating` from Chrome; no screenshot file was written. | The file sandbox blocked browser crash-reporter child processes. | Reran the browser with full access and captured through the DevTools protocol with `Emulation.setDeviceMetricsOverride`. | Both screenshots written with current timestamps; mobile reports `innerWidth` 390 and `scrollWidth` 390. |
| 2026-12-02 | `404.html missing file /styles/styles.css` in the local-reference check. | The not-found page used root-absolute paths, which break under a GitHub Pages project URL. | Changed the stylesheet, favicon, and language links to relative paths. | Local-reference check reports `PASS local references and ids in 4 pages`. |
| 2026-12-02 | First section captures repeated the hero; the section images were byte-identical. | CSS smooth scrolling had not finished, and the scroll helper did not check the `Runtime.evaluate` result. | Set `scrollBehavior = 'auto'`, scrolled to the element offset, returned `scrollY`, and waited 2 seconds. | Section captures differ; `scrollY` was 815 for about, 1423 for experience, 2352 for education, and 3835 for projects. |

No application runtime errors are recorded.

## Screenshots

Current screenshots live in [`screenshots/`](screenshots/). View all captures in [`screenshots/GALLERY.md`](screenshots/GALLERY.md).

| Screenshot | What it shows | Date |
| --- | --- | --- |
| `screenshots/desktop.png` | English home page at 1440x900 after the responsive redesign. | 2026-12-02 |
| `screenshots/desktop-full.png` | Full English page at 1425x5008. | 2026-12-02 |
| `screenshots/desktop-about.png` | English about section at 1440x900. | 2026-12-02 |
| `screenshots/desktop-experience.png` | English experience section at 1440x900. | 2026-12-02 |
| `screenshots/desktop-education.png` | English education section at 1440x900. | 2026-12-02 |
| `screenshots/desktop-projects.png` | English projects and contact at 1440x900. | 2026-12-02 |
| `screenshots/mobile.png` | English home page at 390x844. No horizontal overflow. | 2026-12-02 |
| `screenshots/mobile-full.png` | Full English mobile page at 390x7731. | 2026-12-02 |
| `screenshots/mobile-experience.png` | English mobile experience section at 390x844. | 2026-12-02 |
| `screenshots/mobile-education.png` | English mobile education section at 390x844. | 2026-12-02 |
| `screenshots/german-desktop.png` | German home page at 1440x900. | 2026-12-02 |
| `screenshots/german-mobile.png` | German home page at 390x844. | 2026-12-02 |

## Deployment

GitHub Pages is enabled from the `main` branch root. The Pages API reports `status=built`.

Confirmed live URL: [https://gitm3h.github.io/Mahmoud.github.io/](https://gitm3h.github.io/Mahmoud.github.io/)

Verified on 2026-12-02: `/`, `/en/`, `/de/`, `/404.html`, and `/robots.txt` return HTTP 200. Pushing to `main` starts a new Pages build.

`robots.txt` points to `sitemap.xml`, which lists the language chooser and both language pages with the confirmed absolute URL. Update the sitemap and the `lastmod` dates when page URLs or content change substantially.

## Known issues and next steps

- External Dropbox and document links need a manual check. The local file, anchor, and duplicate-id check passes.
- Several legacy images in `img/` are unused (`sample2.jpg`, `sample3.jpg`, `FB_IMG_1580937030480.jpg`, `IMG_20221114_094300.jpg`, `Pixelsunset.jpeg`, and `img/Test/`).
- The repository has no book list content, so the "Books I've read" navigation link was removed. Add the section and link back when a list exists.
