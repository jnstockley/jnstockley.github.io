# Hugo Portfolio Implementation Plan

**Goal**

Build a personal portfolio for Jack Stockley at `https://jstockley.com/` and preserve the existing public static file URLs.

**Architecture**

Hugo builds the Markdown content and copies files from `static/` into the root of `public/`. GitHub Actions packages that directory and deploys it to GitHub Pages on pushes to `main`. The initial site has a single placeholder homepage rendered by Hugoplate, with portfolio content to follow.

**Requirements**

Use Hugo, GitHub Pages, the existing custom domain, and the theme Jack supplies. Limit initial content to a minimal placeholder. Keep static publishing available independently of the theme.

## 1. Reset the Hugo scaffold

- [x] Update `hugo.toml` to use `baseURL = 'https://jstockley.com/'` and `title = 'Jack Stockley'`. Remove the `nojs` theme and its navigation settings. Disable taxonomy and term pages and use HTML-only home output for the placeholder.
- [x] Finish removing the old `themes/nojs` gitlink alongside the in-progress deletion of `.gitmodules`. Preserve the repository history.
- [x] Use Hugoplate’s homepage and keep `content/_index.md` as a title and one-line placeholder. Remove the empty standalone placeholders `content/education.md`, `content/experience.md`, and `content/projects.md`.
- [x] Leave `static/` in place. Confirm that `static/.well-known/webfinger` is copied byte for byte by building with `hugo build --minify --panicOnWarning` into a clean destination and comparing the two files with `cmp`. Confirm that the output includes `index.html` and that `public/` is Git-ignored.

A scratch build with Hugo 0.173.1 rendered the title-only homepage and copied WebFinger byte for byte. Hugo publishes paths relative to `static/`, so `static/files/example.pdf` would be served at `/files/example.pdf`. [Hugo directory structure](https://gohugo.io/getting-started/directory-structure/)

## 2. Build and deploy with GitHub Actions

- [x] Update `.github/workflows/hugo.yml` in place. Keep the push trigger on `main` and manual runs. Add a build on pull requests and gate the deploy job to `main` on push or manual runs.
- [x] Pin the tested Hugo release, initially 0.173.1. Build into `public/`, check that `index.html` exists, and use `cmp` to verify the WebFinger file before upload.
- [x] When updating to `actions/upload-pages-artifact@v5`, set `include-hidden-files: true` so the archive includes `.well-known/webfinger`. Deploy that artifact from the separate `github-pages` environment job after the build succeeds.
- [x] Confirm that **Settings → Pages** uses **GitHub Actions** and still lists `jstockley.com` as the custom domain. After confirming the publishing source, remove the root `CNAME`, the Jekyll `_config.yml`, and `static/.nojekyll`.
- [ ] After the first production run, confirm that the homepage loads over HTTPS at `https://jstockley.com/` and compare the response from `https://jstockley.com/.well-known/webfinger` with the source file. Confirm that a pull request runs the build without deploying.

[Hugo Pages workflow](https://gohugo.io/host-and-deploy/deploy-to-github-pages/) · [Pages artifact inputs](https://github.com/actions/upload-pages-artifact#inputs-) · [GitHub custom domain settings](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site)

## 3. Integrate the supplied theme

- [x] Import Hugoplate as a Hugo module pinned to commit `c71c92463d01`. Install Go and Node.js in CI and use the npm lockfile for Tailwind. The theme supplies the homepage and 404 layouts.
- [ ] Use the theme’s content structure for the profile summary, experience, education, and projects once Jack supplies the content. Preview with `hugo server` and rerun the production build and static-file checks.

## Local development

Use Hugo 0.173.1, Go 1.27.5, and Node.js 24 to match CI. Run `npm ci`, then run `npm run dev` to start the preview or `npm run build` to generate production output.
