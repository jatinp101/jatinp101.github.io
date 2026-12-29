# jatinp101.github.io

Jatin Pandya's portfolio, a Jekyll site published by GitHub Pages.

- `_data/bio.json`: profile, experience, skills and education. The home page and the CV page both read it. `"home": true` puts a highlight on the home page.
- `_data/work.json`: the flows under Selected work.
- `projects/*.md`: project pages. `listed: false` hides one from the lists and keeps its URL.
- `css/site.css`: all styles, including print rules for the CV.

## Preview

```
bundle install
bundle exec jekyll serve
```

## Update the CV PDF

With the preview running, open http://localhost:4000/bio/, print it to PDF on A4 with headers and footers off, and save it as `files/jatin-pandya-cv.pdf`.
