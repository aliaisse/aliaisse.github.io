# aliaisse.com

Source of Ali Isse's personal academic website, published at
**https://aliaisse.com** by GitHub Pages from the `main` branch of this
repository. This is the primary repository for all website updates.

The site is built with Jekyll by GitHub Pages; pushing to `main` deploys it
within a minute or two. `CNAME` holds the custom domain: do not remove it.

## Where things are

- `index.md`: homepage biography
- `_data/profile.yml`: name, position, affiliation, fellowship, links
- `_data/research.yml`, `_data/talks.yml`, `_data/teaching.yml`: page content
- `_pages/`: Research, Talks, Teaching and CV pages
- `_layouts/`, `_includes/site/`, `_sass/site/`, `assets/`: design
- `assets/images/princeton-university-logo.png`: Princeton University logo,
  used with the site owner's authorization

## Notes

- The CV PDF download is disabled: `cv.pdf` is excluded in `_config.yml`
  until an updated CV is provided.
- The site was previously built from `aliaisse/issemehdi` and served at
  aliaisse.com/issemehdi/. That address now redirects here.
- Preview locally with GitHub Pages' Jekyll 3.10 (`github-pages` gem):
  `bundle exec jekyll serve`, then open http://127.0.0.1:4000/.

Built on the Academic Pages / Minimal Mistakes Jekyll theme (MIT License,
see `LICENSE`).
