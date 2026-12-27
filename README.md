# VERSO — studio site

A single-page static site for **VERSO**, an independent design studio in
Hurghada, Egypt, working in brand identity, packaging and editorial.

The site is an index of the studio's published work: eighteen self-initiated
concept projects, each linking to its full case study on
[Behance](https://www.behance.net/versostudio2), plus a short studio
description and contact links.

## What is here

| File | What it is |
| --- | --- |
| `index.html` | The whole page: header, hero, work index, studio, contact, footer. |
| `style.css` | All styling. One stylesheet, no framework, no external fonts. |
| `README.md` | This file. |

## Built with

Plain HTML5 and CSS. No build step, no package manager, no JavaScript, no
external font or asset requests, so the page works offline and from a file.
Type is set in the system serif and system sans stacks; the layout uses CSS
grid, `clamp()` for fluid type, and one media query for narrow screens.

## Live site

<https://youssef2011botros-wq.github.io/verso-studio/> — published from this
repository's `main` branch with GitHub Pages (branch, root folder).

## Run it

Open `index.html` in a browser:

```sh
open index.html          # macOS
xdg-open index.html      # Linux
start index.html         # Windows
```

Or serve the folder locally:

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```

## Notes on content

- Every project listed is a self-initiated concept, not client work. The site
  says so in the hero and in the studio section.
- Project names, categories and case-study links come from the studio's
  Behance profile, which is the source of truth for the portfolio.
- No contact email address is published on the page. Contact is routed to the
  studio's Behance, Instagram and TikTok profiles instead.
- The year in the footer is 2026, the year the studio started publishing.

## License

The code (HTML/CSS) is free to reuse. The project names, copy and portfolio
work belong to VERSO STUDIO.
