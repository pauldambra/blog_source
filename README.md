My super-good awesome-fun blog

Uses GitHub Actions for CI so that I can use Jekyll and plugins.

## to run

`npm run dev`

That installs the npm and Ruby dependencies and serves the site with live reload.

To build once without a terminal attached (e.g. from a script), use `JEKYLL_ENV=production bundle exec jekyll build`. The development build starts a PostCSS server that shuts down as soon as stdin closes.

## spell checking

A pre-commit hook spell checks changed posts with `spellchecker-cli`. Add real words it doesn't know to `.dictionary`.
