# Karim Ali — Local SEO Consulting

Static, responsive consulting portfolio for Karim Ali, an independent Local SEO and Google Maps consultant. The site uses plain HTML, CSS, and lightweight JavaScript and is published from the `main` branch root using GitHub Pages.

## Pages

- `/` — portfolio homepage and service overview.
- `/services/`, `/local-seo-consulting/`, `/google-maps-seo/`, `/google-business-profile/`, `/dental-seo/`, `/healthcare-seo/`, and `/technical-seo-audits/` — individual service pages.
- `/case-studies/`, `/about/`, `/insights/`, `/contact/`, and `/privacy/` — supporting portfolio pages.

Shared site styling and interactions are in `assets/css/site.css` and `assets/js/site.js`. Pages use absolute GitHub Pages paths rooted at `/local-seo-portfolio/`; retain that base path if the repository name or hosting setup changes.

## Contact form setup

The contact form is intentionally not connected to a provider. It uses a `method="dialog"` form inside an open dialog so that without JavaScript, a native form submission cannot send data to the current page or an external endpoint. With JavaScript, required fields are validated in the browser, then a clear message says the inquiry has **not** been sent. The form implementation performs no network requests and contains no endpoint configuration. Visitors can use the direct email link instead.

To connect a form provider:

1. Choose a provider and create a submission endpoint that accepts browser-originated `POST` requests with JSON and returns a successful HTTP status only after accepting the submission.
2. Configure the provider's allowed origin/CORS settings for `https://kimokimokimo858585-ops.github.io`.
3. Only after choosing and verifying the provider and authorizing its use, implement its submission handler in `assets/js/site.js`. Until then, do not add an endpoint or network request; the current form intentionally performs browser-only validation.
4. Confirm the provider accepts the field names `name`, `business`, `email`, `website`, `country`, `service`, and `details`.
5. Test successful delivery and failure responses only after provider authorization. Update `/privacy/` to identify the provider, data handling, retention, and any relevant privacy terms before collecting submissions.

Do not put private API keys or secrets in this public repository. If the provider requires a secret, use a server-side integration rather than exposing it in the browser.

## Publishing

The repository's GitHub Pages configuration is set to deploy the `main` branch root (`/(root)`). No build step is required. Commit static assets and pages directly to `main`; GitHub Pages serves each directory's `index.html` at its trailing-slash URL.

The sitemap and robots file use the current GitHub Pages site URL:

- `sitemap.xml`
- `robots.txt`

Update canonical URLs, sitemap URLs, and root-relative asset/navigation paths if the site moves to a custom domain or a differently named repository.

## Accuracy and content notes

- Existing anonymized engagement claims were carried over as reported summaries; missing client types, measurement details, exact figures, and source records are explicitly identified as not stated.
- The dental case-study block is a labeled editable template, not a client result.
- Credentials shown on the site are those already listed in the previous portfolio. No client names, testimonial quotes, rankings, or additional metrics were added.
- The decorative homepage map is an illustrative concept and contains no live dashboard, client data, or ranking information.
- LinkedIn and external booking URLs were not present in the existing project, so the site does not invent or link to them.
- The website does not currently include a dedicated Open Graph image. Add a verified brand image and its metadata when one is available.
