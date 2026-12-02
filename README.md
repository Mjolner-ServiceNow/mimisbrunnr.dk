# Mjølner Informatics Documentation

This repository contains the Mjølner Informatics documentation site for its ServiceNow apps. The site is built with Jekyll and the Minimal Mistakes theme.

The published site is available at [mimisbrunnr.dk](https://mimisbrunnr.dk).

## Documentation

Product documentation is organized under `_docs/`:

- `_docs/automation-app/` — Automation App
- `_docs/feedback-app/` — Feedback App
- `_docs/integration-app/` — Integration App
- `_docs/rights-management-app/` — Rights Management App

The homepage and standalone pages are in `_pages/`. Navigation labels and links are maintained in `_data/navigation.yml`.

## Local Development

You need Ruby 3.1 and Bundler. Install the Ruby dependencies, then start the Jekyll development server:

```sh
bundle install
bundle exec jekyll serve
```

Open <http://localhost:4000>. Jekyll rebuilds the site as you edit content. To generate the static site without starting the server:

```sh
bundle exec jekyll build
```

The generated site is written to `_site/`.

## Validation

The GitHub Actions workflow builds the site and checks its generated HTML with HTMLProofer. To run the check locally after building:

```sh
bundle exec htmlproofer _site --disable-external
```

## JavaScript Assets

Most contributors do not need Node.js. If you change source JavaScript under `assets/js/`, install the npm dependencies and rebuild the bundled asset:

```sh
npm install
npm run build:js
```

## Deployment

GitHub Actions builds and deploys the site to GitHub Pages when changes are pushed to `main` or `master`. A workflow run can also be started manually from the repository's Actions tab.
