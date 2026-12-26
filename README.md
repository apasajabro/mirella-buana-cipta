# Company website

English-language Astro website for Android software development and Android game publishing. See [the wireframe](docs/wireframe.md).

```sh
npm ci
npm run dev
npm run build
```

GitHub Actions builds and publishes `main` to GitHub Pages. Builds without `SITE_URL` use preview indexing settings. Replace the labeled example contact details in `src/components/Contact.astro` when the official public details are available, and update the website policy at the same time.

For a product-specific privacy policy, add `src/data/app-privacy-policies/<app-slug>.md` with `appName`, `description`, and a quoted ISO `effectiveDate` in the front matter, followed by the policy. Use the published `/privacy-center/<app-slug>/` URL in the app and its store listing.
