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

Course-specific information is on the Courses page. Configure each course's
Google Form embed URL in its `signup_form_embed` front matter field. Set the
free course form's confirmation message to link to OpenClassrooms. For the paid
AI course, set its form confirmation to `/courses/gen-ai-intensive-payment/`,
then add your hosted Paystack or Flutterwave URLs to that page's
`checkout_url_ngn` and `checkout_url_usd` fields. Set the USD checkout amount
to the equivalent you choose for ₦1,500, and configure successful payments to
redirect to Kaggle. GitHub Pages cannot create or verify payments itself.
Google Forms can show a next-step link after email submission, but GitHub Pages
cannot enforce email signup or protect a public course link. The sample course
signup forms and payment links still need to be created and connected.

## Deploy

The GitHub Actions workflow builds and deploys the site when changes are pushed
to `main`. In the repository settings, enable GitHub Pages and select **GitHub
Actions** as the deployment source.

License and third-party notices are included in `LICENSE.md` and `NOTICE.md`.
