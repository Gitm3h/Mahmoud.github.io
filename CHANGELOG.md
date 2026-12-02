# Changelog

All notable changes to this project are documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added

- Project README with setup, pages, deployment status, and screenshots.
- Development log with imported history, build log, errors, deployment notes, and known issues.
- Project agent instructions.
- Desktop and mobile screenshots.
- Standard ignore rules.
- Responsive layout with mobile header, single-column sections, and fluid typography.
- Real German content for the whole German page.
- Working language switch between English and German.
- Bilingual `404.html`, `robots.txt`, `.nojekyll`, and an SVG favicon.
- MIT `LICENSE`.
- Added a verified Live demo link in the README for `https://gitm3h.github.io/Mahmoud.github.io/`.
- Enabled GitHub Pages from the `main` branch root.
- Added `sitemap.xml` and a `Sitemap:` line in `robots.txt` for the confirmed public URL.
- Registered the live demo URL in the hub `projects.json` registry and regenerated `PROJECTS.md`.
- Added full-page and section screenshots of the live site for English and German, desktop and mobile.
- Added `docs/screenshots/GALLERY.md` and linked it from the README and screenshot notes.
- Skip link, image alternative texts, labelled social links, and `rel="noopener"` on external links.
- Visible focus styles and semantic section and job markup.

### Changed

- Replaced the placeholder contact form with a mailto call to action.
- Contact and footer links now point to real sections.
- Moved dates into their own job metadata lines.
- Removed the dead "Books I've read" navigation link because the repository has no book list content.
- Removed two empty project cards and kept the documented SPRAR project.
- Removed dead FAQ, Services, and Privacy Policy footer links and the empty Twitter link.
- Replaced the unused Poppins font name with the system UI font stack.

### Fixed

- Mobile navigation and hero content no longer overflow the viewport at 390px width.
- The language switch no longer links to the current language.
- Duplicate `job` and certificate `id` values are gone.
- Corrected the "representative" typo and trimmed untranslated English text from the German page.
- Removed an unterminated `mailto` attribute and stray closing tags.
- Removed the non-functional contact form, which had no backend in scope.

### Known issues

- The Dropbox resume link and document assets still need a manual link check.
- Several legacy images in `img/` are unused.
