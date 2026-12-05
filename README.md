# gistwithhollad

The website of Hollad Esther, also known as gistwithhollad. It shares
opportunities, learning resources, courses, videos, and other useful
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
YouTube embeds and Google Forms email signups. Set the Google Form's
confirmation message to link to the next step. For paid resources, use the
payment provider to control access after payment; GitHub Pages cannot protect
private links.

## Deploy

The GitHub Actions workflow builds and deploys the site when changes are pushed
to `main`. In the repository settings, enable GitHub Pages and select **GitHub
Actions** as the deployment source.

License and third-party notices are included in `LICENSE.md` and `NOTICE.md`.
