# Repository Instructions

## Project overview

This is a framework-free static portfolio hosted by Cloudflare Pages. It uses semantic HTML, one consolidated CSS file, and one shared vanilla JavaScript file; there is no package manifest or application build step.

- `index.html` is the main portfolio and landing page. The privacy, terms, and 404 pages are separate HTML documents.
- `all-in-one.css` contains the shared light/dark theme variables, layout, responsive rules, components, and modal styles.
- `script.js` owns DOM-ready behavior: navigation, scrollspy, mobile menu, theme persistence, scroll-to-top, resume/certificate modals, reduced-motion handling, and contact submission.
- `img/` contains local WebP and PNG assets; `SandeshPatel_Resume.pdf.pdf` is the repository copy of the resume.
- `sitemap.xml`, `robots.txt`, `404.html`, and the verification HTML file support crawling and hosting behavior.

## Commands

There is no package-based build, test runner, or linter in this repository.

Serve the site locally:

```bash
python3 -m http.server 8080
```

Open `http://localhost:8080/`. Start the server from the repository root so relative assets and page links resolve correctly.

Deploy manually from the repository root:

```bash
npx wrangler@latest pages deploy . --project-name=sandesh-portfolio --branch=main
```

Deployment credentials are supplied through the `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` environment variables where applicable. The GitHub Actions workflow at `.github/workflows/deploy.yml` deploys pushes to `main`, merged pull requests to `main`, and manual workflow runs. It requires the `CLOUDFLARE_API_TOKEN` GitHub secret.

Pushing `main` also invokes the local `.git/hooks/pre-push` hook, which attempts the same Wrangler deployment. There is no test command or single-test command.

## Architecture and integration points

- All HTML pages load `all-in-one.css`.
- All HTML pages load the shared `script.js`; the main page uses a static hero headline without an external typing library.
- `index.html` accepts `?palette=teal|navy|forest|burgundy|amber|slate|plum|copper|olive|cyan` to preview color variants, all styled through `all-in-one.css`.
- The main page is organized by section IDs used by navigation and scrollspy, for example `#home`, `#about`, `#services`, `#projects`, `#skills`, `#experience`, `#certificates`, and `#contact`.
- Keep anchor targets and `script.js` scrollspy selectors aligned when adding or renaming sections.
- The contact form posts asynchronously to Formspree at `https://formspree.io/f/mnndjpkj`; preserve the existing form field names and in-page status element.
- The resume modal can be overridden at runtime in this priority order: `?resumeUrl=...`, `window.RESUME_URL`, `localStorage.resumeUrl`, then `script.js`'s default URL.
- `vercel.json` provides a filesystem-first fallback to `404.html` for deployments that use Vercel routing; Cloudflare Pages behavior is governed by the deployed files and its workflow.

## Conventions

- Use the existing CSS custom properties for colors and surfaces. Add a corresponding light and dark value in `:root` and `html[data-theme="dark"]` rather than introducing page-specific hard-coded colors.
- Preserve the repository's mobile-first overflow constraints: `html` and `body` are width-bounded and `overflow-x: hidden`; media queries cover the 320px through desktop layouts.
- Keep the header sticky and account for its height with `scroll-margin-top` on navigable sections.
- Theme state is persisted as `localStorage.theme` and defaults to `prefers-color-scheme`; keep the `data-theme="dark"` attribute and theme button text synchronized.
- JavaScript is guarded for missing elements and registered inside `DOMContentLoaded`. Extend shared behavior there rather than duplicating page initialization.
- Modals use the shared `.modal` styles and close on backdrop/Escape. Keep dialog `aria-hidden`, focusable controls, and body overflow state synchronized.
- When adding animated behavior, honor `prefers-reduced-motion`.
- Prefer WebP assets for local images, retain meaningful `alt` text, and use lazy loading for below-the-fold images.
- Update `index.html` metadata, JSON-LD, canonical URLs, Open Graph/Twitter tags, `sitemap.xml`, and links in the footer/legal pages when changing a public URL or adding a public page.
