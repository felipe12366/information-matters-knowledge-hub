# Cloudflare deployment — Information Matters Knowledge Hub

Status: deployment-ready static-site package; not yet connected to a live Cloudflare account or public domain.

## Architecture
- Static HTML, CSS, JavaScript and JSON; no framework, build dependencies, database or server required.
- Dedicated GitHub repository: `information-matters-knowledge-hub`.
- Hosting: Cloudflare Pages, connected to the dedicated GitHub repository.
- Production branch: `main`.
- Build command: `exit 0` (no compilation step).
- Build output directory: `/` (repository root).
- Public identity: Information Matters Editorial Desk. Do not expose a personal name in site copy, metadata, footer or public contact details.

## Connect GitHub to Cloudflare
1. Sign in to the Cloudflare dashboard and open **Workers & Pages**.
2. Create an application and choose **Pages** / **Import an existing Git repository**.
3. Connect the GitHub account or organisation that owns `information-matters-knowledge-hub`.
4. Install/authorise the Cloudflare Workers & Pages GitHub App for this repository. Prefer access to only this repository, not all repositories.
5. Select `information-matters-knowledge-hub` and configure:
   - Production branch: `main`
   - Framework preset: None
   - Build command: `exit 0`
   - Build output directory: `/`
6. Save and deploy. Cloudflare should issue a temporary `*.pages.dev` address.
7. Test homepage, resources, templates, learning, projects and about pages on desktop and mobile before adding a custom domain.

## Custom domain
1. Choose and register the final brand domain. No domain is selected or purchased by this package.
2. Add the domain to the relevant Cloudflare account (if it is not already managed there).
3. In the Pages project, open **Custom domains** and add the domain, e.g. `example.com` and optionally `www.example.com`.
4. Follow Cloudflare's exact DNS instructions. Do not guess or manually substitute records. If the domain is registered elsewhere, update DNS/nameservers only after reviewing existing email and website records.
5. Choose one canonical hostname (apex or `www`) and configure a redirect from the other.
6. Once the final domain is known, add the canonical URL to metadata, sitemap and robots directives, then verify HTTPS and redirects.

## Release and editorial control
- Use a non-production branch for changes and Cloudflare preview deployments for review.
- Merge to `main` only after editorial and technical checks.
- Never publish draft standards as if they were current published editions.
- Do not publish affiliate links until the relevant programme accepts the publisher and the disclosure is in place.
- Do not add analytics, cookies, forms or mailing-list capture until the privacy notice and consent requirements are assessed.

## Required account actions
The site owner must authorise Cloudflare's GitHub App and connect the Cloudflare account. The assistant cannot access or authorise a private Cloudflare account without an explicit connected integration. Domain registration and any paid purchase require the owner's approval.

## Official Cloudflare guidance
- Git integration: https://developers.cloudflare.com/pages/configuration/git-integration/
- Static HTML deployment: https://developers.cloudflare.com/pages/framework-guides/deploy-anything/
- GitHub integration and repository permissions: https://developers.cloudflare.com/pages/configuration/git-integration/github-integration/
