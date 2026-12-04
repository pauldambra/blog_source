My super-good awesome-fun blog

Uses GitHub Actions for CI so that I can use Jekyll and plugins.

## to run

`npm run dev`

That installs the npm and Ruby dependencies, builds the CSS, and serves the site with live reload while Tailwind rebuilds the CSS on changes.

The Tailwind source is `_css/main.css`. It builds to `assets/css/main.css`, which is not committed. To build once: `npm run css && bundle exec jekyll build`.

## spell checking

A pre-commit hook spell checks changed posts with `spellchecker-cli`. Add real words it doesn't know to `.dictionary`.
