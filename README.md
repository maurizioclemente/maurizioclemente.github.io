# maurizioclemente.github.io

Personal academic website of Maurizio Clemente, built on the [Academic Pages](https://github.com/academicpages/academicpages.github.io) Jekyll template and published with GitHub Pages at <https://maurizioclemente.github.io>.

## How the site is organized

Content is stored once, as structured data, and the pages are generated from it.

| To update | Edit |
|---|---|
| Publications (all pages) | `_data/publications.yml` |
| News on the homepage | `_data/news.yml` |
| Awards | `_data/awards.yml` |
| Invited talks | `_data/talks.yml` |
| Courses and supervised students | `_data/teaching.yml` |
| Experience, education, tools, languages, reviewing | `_data/cv.yml` |
| Sidebar links, photo, Google Scholar numbers, CV PDF | `_config.yml` |
| Header menu | `_data/navigation.yml` |
| Page text (About, Projects, Software, ...) | `_pages/*.md` |
| Colors and layout | `_sass/layout/_custom.scss` |

### Adding a publication

Add an entry at the top of its group in `_data/publications.yml`:

```yaml
- type: journal          # journal | conference | abstract | submitted | preparation
  authors: "M. Clemente, A. Author, and B. Author"
  title: "Title in sentence case"
  venue: "Journal name"
  details: "12, 123456"  # volume, pages, location (optional)
  year: 2027
  doi: "10.xxxx/xxxxx"   # optional; also arxiv: and url:
  theme: battery         # groups it on the Projects page
  selected: true         # optional: show it on the homepage
```

When a manuscript is accepted, change its `type` and add the venue details.

### Updating the CV PDF

Put the PDF in `files/` and set `cv_pdf` in `_config.yml` to its file name. The CV page then shows a download button.

## Deployment

Every push to `master` runs `.github/workflows/jekyll.yml`, which builds the site and publishes it to GitHub Pages. In the repository settings, under Pages, the source must be set to "GitHub Actions".

## Local preview

```bash
bundle install
bundle exec jekyll serve -l -H localhost
```

The site is then available at <http://localhost:4000>.
