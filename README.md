# HTML Portfolio

My first personal portfolio website, built with plain HTML while learning web development. It introduces me as a web developer and links to a set of small practice projects, with separate About Me and Contact Me pages. It marks the start of my web development journey — my later work (full-stack apps, Python automation, and AI projects) is in my other repositories and on my GitHub profile.

## Features
- Home page (`index.html`) with a short introduction and links to practice projects (Movie Ranking and Birthday Invite)
- About Me page (`about.html`) and Contact Me page (`contact.html`)
- Standalone practice pages in the repo root, including `filmproject.html`, `birtday roject.html`, `Myfist website.html`, and `more about my project.html`
- Inline styling only — no frameworks, build tools, or JavaScript

## Tech stack
- HTML
- Inline CSS (`style` attributes)

## How it works
The site is a set of static HTML pages. `index.html` is the entry point; it links to the About Me and Contact Me pages and shows preview images for the practice projects. Note: some of the project links in `index.html` point to a `public/` folder layout from the original course project, while the practice pages themselves are in the repository root.

## Setup and run
No installation or build step is needed:

```bash
git clone https://github.com/fuad-tafese-dev/html-portfolio.git
cd html-portfolio
```

Then open `index.html` in a browser, or serve the folder with any static file server, for example:

```bash
python -m http.server
```

## Author
Fuad Tafese — github.com/fuad-tafese-dev
