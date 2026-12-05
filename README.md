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

Manage courses and digital products through the Sveltia CMS admin at `/admin/`.
See [ADMIN_SETUP.md](ADMIN_SETUP.md) to deploy its Cloudflare authentication
Worker and connect the catalog. Only cover images should be uploaded to this
public repository; paid files need a delivery service that protects downloads.

The sample course Google Forms and hosted payment links still need to be
created and connected. The paid AI course uses the `/courses/gen-ai-intensive-payment/`
page, with checkout URLs in `checkout_url_ngn` and `checkout_url_usd`. Configure
successful payments to deliver the product or redirect to the course. GitHub
Pages cannot create or verify payments or enforce email signup.

## Deploy

The GitHub Actions workflow builds and deploys the site when changes are pushed
to `main`. In the repository settings, enable GitHub Pages and select **GitHub
Actions** as the deployment source.

License and third-party notices are included in `LICENSE.md` and `NOTICE.md`.
