# academic.mseri.me

Static site built by GitHub Pages with Jekyll.

- `_layouts/default.html`: the shared `<head>`, sidebar and footer.
- `_data/nav.yml`: the menu entries.
- Each page starts with front matter: `title`, and optionally `keywords`,
  `katex: true` (loads KaTeX), and `sections` (in-page links shown under the
  current menu entry on wide screens).
- Files without front matter (e.g. `events/2023-11-10/`) are copied as they are.

## Local preview

Requires Ruby >= 3 (e.g. `brew install ruby`; the macOS system Ruby is too old).

    bundle install
    bundle exec jekyll serve

then open http://localhost:4000/index.htm.
