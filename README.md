# HTML Portfolio

My first personal portfolio website, built with plain HTML while learning web development. It introduces me as a web developer and links to a set of small practice projects, with separate About Me and Contact Me pages. It marks the start of my web development journey — my later work (full-stack apps, Python automation, and AI projects) is in my other repositories and on my GitHub profile.

## Features
- Home page (`index.html`) with a short introduction and links to practice projects: Movie Ranking, Birthday Invite, and more (`more.html`)
- About Me page (`about.html`) and Contact Me page (`contact.html`)
- Project pages with images: `film.html`, `birthday.html`, and `my-favorite-website.html`
- Inline styling only — no frameworks, build tools, or JavaScript

## Tech stack
- HTML
- Inline CSS (`style` attributes)

## How it works
The site is a set of static HTML pages linked together with relative URLs. `index.html` is the entry point; it links to the project pages and to `about.html` and `contact.html`. Images live in `assets/images/` and are referenced with relative paths.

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
