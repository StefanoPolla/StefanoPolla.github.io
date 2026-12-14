# stefanopolla.com

Source of my academic homepage, [stefanopolla.com](https://stefanopolla.com).

Built with Jekyll on the [al-folio](https://github.com/alshedivat/al-folio) theme (MIT licence, see [LICENSE](LICENSE)). Every push to `main` is built by GitHub Actions ([deploy.yml](.github/workflows/deploy.yml)) and published to the `gh-pages` branch.

- Homepage text: `_pages/about.md`
- Publications: `_bibliography/papers.bib`
- Site settings: `_config.yml`

## Local build

```bash
bundle install
JEKYLL_ENV=production bundle exec jekyll serve
```
