# SkyCreatures

Optical navigation for drones and unmanned ground vehicles: navigation without GNSS.

Live at <https://skycreatures.com>, served by GitHub Pages.

## Run locally

```bash
bundle install
bundle exec jekyll serve
```

Then open <http://localhost:4000>.

## Structure

- `index.html`: home page content
- `_config.yml`: site title, description, social links, analytics ID
- `_layouts/`, `_includes/`, `_sass/`, `assets/`: site template
- `img/`: images
- `uk/`: Ukrainian versions of the pages
- `_data/i18n.yml`: menu, footer and subtitle text in each language

## Languages

English is the default and lives at the site root; Ukrainian lives under `/uk/`.
Each page has `lang` (`en` or `uk`) and `ref` in its front matter. Pages with the
same `ref` are translations of each other: the EN | UA switcher and the `hreflang`
tags link them together.

To add a page in both languages, create e.g. `about.html` with `lang: en`,
`ref: about`, `permalink: /about/`, and `uk/about.html` with `lang: uk`,
`ref: about`, `permalink: /uk/about/`.

Built on the [Clean Blog Jekyll](https://github.com/StartBootstrap/startbootstrap-clean-blog-jekyll) template by Start Bootstrap (MIT, see `LICENSE`).
