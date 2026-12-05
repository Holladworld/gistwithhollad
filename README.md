# gistwithhollad

Portfolio of Holland Esther, also known as gistwithhollad. This Jekyll site
shares opportunities, learning resources, courses, videos, and other useful
discoveries.

## Local preview

Install Ruby and Bundler, then run:

```sh
bundle install
bundle exec jekyll serve
```

Open `http://localhost:4000` in a browser.

## Add an opportunity

Add a Markdown file in `_opportunities/` with its title, description, image,
type, and signup form URL in the YAML front matter. The details page supports
YouTube embeds and Google Forms email signups. See [PORTFOLIO.md](PORTFOLIO.md)
for the content format and signup/payment setup.

## Deploy

The GitHub Actions workflow builds and deploys the site when changes are pushed
to `main`. In the repository settings, enable GitHub Pages and select **GitHub
Actions** as the deployment source.

This site is built with [Hydejack](https://hydejack.com/). The Hydejack license
and notices are retained in this repository.
