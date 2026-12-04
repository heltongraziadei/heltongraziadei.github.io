# heltongraziadei.github.io

Personal academic website of Helton Graziadei, built with [al-folio](https://github.com/alshedivat/al-folio) (Jekyll) and deployed to GitHub Pages by GitHub Actions.

## Where to edit

| What | File |
| --- | --- |
| Bio, photo caption | `_pages/about.md` (photo: `assets/img/prof_pic.jpg`) |
| Publications | `_bibliography/papers.bib` — `selected = {true}` puts a paper on the home page |
| Venue badges (colours/links) | `_data/venues.yml` |
| News | one file per item in `_news/` |
| Talks | `_pages/talks.md` |
| Courses | one file per course in `_teachings/` |
| Social links | `_data/socials.yml` |
| Site settings | `_config.yml` |

Every push to `master` rebuilds the site (Actions → *Deploy site*) and publishes it to the `gh-pages` branch.
