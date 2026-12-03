# kevintang.org

Personal academic website of Kevin Tang, built with [al-folio](https://github.com/alshedivat/al-folio) (Jekyll) and deployed to GitHub Pages by GitHub Actions.

## Where things live

| To change…                        | Edit                                                                                    |
| --------------------------------- | --------------------------------------------------------------------------------------- |
| Bio, photo, address (home page)   | `_pages/about.md`, `assets/img/prof_pic.jpg`                                            |
| News on the home page             | add a file to `_news/` (copy an existing one, change `date:` and the text)              |
| Publications                      | `_bibliography/papers.bib` (published) and `_bibliography/preprints.bib`                |
| Selected papers on the home page  | add `selected = {true}` to a BibTeX entry                                              |
| Research themes / project pages   | `_projects/*.md` (`category: current themes` or `earlier projects`)                    |
| Code & data, teaching, CV pages   | `_pages/repositories.md`, `_pages/teaching.md`, `_pages/cv.md`                          |
| Social / profile icons            | `_data/socials.yml`                                                                     |
| Site title, URL, features         | `_config.yml`                                                                           |
| PDFs (papers, CV, slides)         | `Files/` (unchanged from the old site, so existing links keep working)                  |

### Adding a paper

Append the BibTeX entry to `_bibliography/papers.bib` and, optionally, add these extra fields:

```bibtex
  abbr        = {Interspeech},                  % badge shown on the left
  pdf         = {https://www.kevintang.org/Files/publications/Name.pdf},
  code        = {https://github.com/... or https://osf.io/...},
  preview     = {Name.jpg},                     % image in assets/img/publication_preview/
  bibtex_show = {true},
  selected    = {true},                         % also show on the home page
```

## Deployment

Every push to `master` runs `.github/workflows/deploy.yml`, which builds the site and publishes it to the `gh-pages` branch. One-time setup in the repository settings:

1. **Settings → Actions → General → Workflow permissions:** select _Read and write permissions_.
2. After the first successful "Deploy site" run: **Settings → Pages → Build and deployment:** Source _Deploy from a branch_, branch `gh-pages`, folder `/ (root)`. Keep the custom domain `www.kevintang.org`.

## Local preview (optional)

```bash
bundle install
bundle exec jekyll serve    # http://localhost:4000
```

or with Docker: `docker compose up` (http://localhost:8080).
