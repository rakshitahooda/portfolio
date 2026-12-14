# Rakshita Hooda Portfolio

A single-page static portfolio site for Rakshita Hooda, an AI/ML engineer and systems builder. The live site is served from GitHub Pages at [rakshitahooda.github.io/portfolio](https://rakshitahooda.github.io/portfolio/).

[![Checks](https://github.com/rakshitahooda/portfolio/actions/workflows/checks.yml/badge.svg?branch=main)](https://github.com/rakshitahooda/portfolio/actions/workflows/checks.yml)


## What is on the page

- **Home** (`#home`): hero section with the name and a short introduction.
- **About** (`#about`): background and current focus.
- **Tech stack** (`#tech-stack`): filterable list of languages, tools and libraries.
- **Projects** (`#projects`): selected work with links to the source repositories, including KnowSphere AI, a fraud detection engine, and the job scheduling system.
- **Experience** (`#experience`): practical project experience and education.
- **Contact** (`#contact`): email and profile links.

The page also includes a small interactive dossier modal and a copy-email action. Those behaviors are implemented inline in `index.html`; there is no build step.

## How to view it

Open `index.html` directly in a modern browser, or serve the folder locally:

```powershell
py -m http.server 8000 --bind 127.0.0.1
```

Then open `http://127.0.0.1:8000/`. If `py` is not installed but Python is, use `python -m http.server 8000 --bind 127.0.0.1`.

On macOS/Linux, from the repository root:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Then open `http://127.0.0.1:8000/`.

The page loads fonts, icons and the Tailwind CSS CDN, so an internet connection is needed for the full styling. The layout is responsive and works without a separate build or bundler.

## Project structure

```text
portfolio/
├── .github/workflows/checks.yml   CI page checks
├── .gitignore   OS and editor noise
├── LICENSE      MIT License
├── README.md    this file
└── index.html   complete single-file page: markup, styles and scripts
```

All content is in this one file. Edit `index.html` to update text, project links or layout, then push to `main` to update the published site.

## Project links

- [KnowSphere AI](https://github.com/rakshitahooda/knowsphere-ai)
- [Fraud Detection Engine](https://github.com/rakshitahooda/credit-card-fraud-autoencoder)
- [Job Scheduling System](https://github.com/rakshitahooda/job-scheduling-system)
- [GitHub profile](https://github.com/rakshitahooda)

## License

This site is released under the MIT License. See [LICENSE](LICENSE) for details.
