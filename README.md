# Mahmoud El Mekdad Portfolio

Bilingual personal portfolio for Mahmoud El Mekdad. Static HTML and CSS with English and German pages.

Imported from [Gitm3h/Mahmoud.github.io](https://github.com/Gitm3h/Mahmoud.github.io) on 2026-12-02.

## Live demo

[Open the live portfolio](https://gitm3h.github.io/Mahmoud.github.io/)

## Screenshot

![Portfolio desktop screenshot](docs/screenshots/desktop.png)

Mobile screenshot: [docs/screenshots/mobile.png](docs/screenshots/mobile.png). The 390px layout is checked and has no horizontal overflow.

More captures: [full pages, section views, and German pages](docs/screenshots/GALLERY.md).

## Stack

- HTML5
- CSS3
- Static image and document assets
- Boxicons from the unpkg CDN

No build step, framework, or package manager. Fonts use the system UI stack, so no external font request is needed.

## Pages

- `/`: language chooser. Redirects to `/en/`.
- `/en/`: English portfolio.
- `/de/`: German portfolio.
- `/404.html`: bilingual not-found page.

`robots.txt`, `sitemap.xml`, `.nojekyll`, and an SVG favicon are included. The site uses relative paths, so it works from a GitHub Pages project URL as well as a domain root.

## Features

- Responsive layout for desktop, tablet, and mobile widths.
- Working language switch between `/en/` and `/de/`.
- Real German content, not a copy of the English page.
- Profile, experience, education, projects, and contact sections with a mailto call to action.
- Descriptive image alternative texts, a skip link, and labelled social links.
- `LICENSE` (MIT) for the site code and design.

## Run

From this folder:

```bash
python -m http.server 8000
```

Open `http://localhost:8000/en/` or `http://localhost:8000/de/`.

Opening `index.html` directly also works, but a local server matches the deployed paths more closely.

## Build and test

There is no build step.

Check:

- Both language pages load without missing local assets.
- The language switch reaches the other language.
- Layout works at desktop width and at 390px mobile width with no horizontal scroll.
- `/404.html` loads with its stylesheet and links.
- Run the hub standards audit from the hub folder.

## Documentation

- [Development log](docs/DEVELOPMENT.md): history, setup, decisions, build log, errors, screenshots, deployment, known issues.
- [Changelog](CHANGELOG.md): unreleased and released changes.
- [Screenshot rules](docs/screenshots/README.md).

## Deploy

GitHub Pages is enabled from the `main` branch root. The site is live at [https://gitm3h.github.io/Mahmoud.github.io/](https://gitm3h.github.io/Mahmoud.github.io/). The confirmed URL is also listed in the [development log](docs/DEVELOPMENT.md#deployment).

The site is static. Pushing to `main` triggers a new Pages build. The relative paths, `404.html`, and `sitemap.xml` use the project-site URL.

Do not claim a different URL until another host confirms it.

## License

Site code and design are released under the [MIT License](LICENSE). Personal text, photos, certificates, and documents remain the property of Mahmoud El Mekdad.

## Status

Active. Updated on 2026-12-02 with a responsive redesign, real German content, working language switch, standard site files, and a live GitHub Pages deployment.
