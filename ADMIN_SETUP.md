# Catalog admin setup

The admin is at `/admin/` and uses Sveltia CMS to create or edit entries in
`_opportunities/`. Those entries publish to the Courses and Products pages when
GitHub Pages rebuilds the site.

## Connect secure admin access

GitHub Pages cannot keep a GitHub App secret private, so the CMS connects to
GitHub through Sveltia CMS Additions, a Cloudflare Worker:

1. Deploy the official [Sveltia CMS Additions Cloudflare Worker](https://deploy.workers.cloudflare.com/?url=https://github.com/sveltia/sveltia-cms-additions/tree/main/templates/cloudflare).
2. During setup, generate a unique `ADMIN_SECRET`, save it in a password manager, and do not add it to this repository.
3. Copy the Worker URL from Cloudflare and replace `YOUR-CLOUDFLARE-WORKER` in `admin/config.yml` with the deployed Worker hostname.
4. Push that configuration change, then open `/admin/` on the website and choose **Use Admin Secret**. The setup wizard creates the CMS admin and a GitHub App. Install the App only on `Holladworld/gistwithhollad`.
5. In Cloudflare, keep the Worker and its data private. Use a unique admin password and enable two-factor authentication on GitHub and Cloudflare.

The Worker provides login and scoped GitHub access. It does not host the public
site; GitHub Pages continues to build and serve the catalog.

## Add a course or digital product

In the admin, open **Courses and products** and create an entry. Choose Course
or Digital product, select a format (such as video, PDF, eBook, download, or
external link), then choose Free or Paid. Add a description, cover image, and
full details. A course appears on Courses; a digital product appears on
Products and the homepage.

The CMS uploads cover images to `assets/uploads`, which is public. Do not upload
paid PDFs or other private files there. The **Free public download** field
uploads a file to the same public folder, so use it only for materials you
intend to make publicly accessible. For paid files, enter a delivery URL from a
service that releases downloads only after successful payment. GitHub Pages is
static and cannot protect files, verify a payment, or enforce email signup.

For free items, use a Google Form that collects email and put the public
destination link in its confirmation message. For paid items, set the form's
confirmation to the payment options page, add the hosted Paystack or Flutterwave
checkout URL to that page, and configure the payment provider to deliver the
file or send the customer to the course after payment.
