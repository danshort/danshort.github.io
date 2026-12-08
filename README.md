# Dan's README

This is the repo for my personal readme file, hosted through GitHub Pages, at [readme.dansshorts.com](https://readme.dansshorts.com).

This site was built with [11ty](https://www.11ty.dev), and major parts of it were coded using [Claude](https://claude.ai) as a way to experiment with AI code generation, and learn about the pitfalls and triumphs of agentic AI and parts of 11ty that I haven't used in the past.

It's a work in progress, like myself, and will change and evolve over time. It's small, but it works for me. Feel free to fork the repo and build your own if you'd like.

## Content

Pages are Markdown files in `src/`, rendered through the layouts in `src/_includes/layouts/`:

- `index.md` - the README itself (`base.njk`)
- `management.md` - a deeper look at my management experience (`base.njk`)
- `brag-sheet.md` - a summary of high-impact achievements (`resume.njk`)
- `resume.md` and `resume-*.md` - my resume, plus variants tailored to specific roles (`resume.njk`)

Site-wide values (name, social links, career start years) live in `src/_data/site.json`. CSS and JS are in `src/css/` and `src/js/`, and are minified at build time.

## Prerequisites

- Node.js 20+

## Local Development

1. Clone this repository
```bash
git clone https://github.com/danshort/danshort.github.io.git
cd danshort.github.io
```

2. Install dependencies
```bash
npm install
```

3. Start local development server
```bash
npm start
```

The site will be available at http://localhost:8080

## Available Scripts

- `npm start` - Starts the development server with live reload
- `npm run build` - Cleans the `docs` folder and builds the site for production
- `npm run clean` - Removes the `docs` folder
- `npm run debug` - Runs build with Eleventy debugging enabled

## Deployment

GitHub Pages serves the committed `docs` folder, so nothing is built on the server. To publish a change:

1. Run `npm run build`
2. Commit the updated `docs` folder along with the source changes
3. Push to `main`

The custom domain is set by `config.domain` in `package.json`. The build writes it to `docs/CNAME`, so that's the only place it needs to change.

[![pages-build-deployment](https://github.com/danshort/danshort.github.io/actions/workflows/pages/pages-build-deployment/badge.svg)](https://github.com/danshort/danshort.github.io/actions/workflows/pages/pages-build-deployment)

## Analytics

Stats are available through [Umami](https://us.umami.is/dashboard), and public statistics (I promise they will _not_ be impressive) can be viewed at the [Umami share URL](https://cloud.umami.is/share/mgCbCBMxdjBwFsyZ/readme.dansshorts.com).

The Umami script is only included in production builds (`npm run build`), so local development with `npm start` doesn't record any stats.
