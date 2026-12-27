# Jack Stockley’s portfolio

This repository builds [jstockley.com](https://jstockley.com/) with [Hugo](https://gohugo.io/) and [Hugoplate](https://themes.gohugo.io/themes/hugoplate/). Hugo renders portfolio pages from Markdown and copies standalone files from `static/`. GitHub Actions builds the site and deploys it to GitHub Pages.

## Run locally

Install the Hugo Extended and Go versions pinned in the [GitHub Actions workflow](.github/workflows/hugo.yml). Use the exact Node.js version in [`package.json`](package.json) under `devEngines.runtime.version`. CI reads the same pin, and npm requires that Node.js version and npm 11.10.0 or later.

```sh
npm ci
npm run dev
```

Open the URL printed by Hugo, normally `http://localhost:1313/`. Run `npm run build` to verify the production build, which writes to `public/`.

## Add a portfolio page

1. Edit [`content/_index.md`](content/_index.md) to update the homepage title and sections. For a separate page, create a Markdown file such as `content/experience.md`.
2. Give the new file a title in its front matter, then add its content below it.

   ```markdown
   +++
   title = "Experience"
   +++

   Add your experience here.
   ```

3. Preview the page at `/experience/`. To add it to the main navigation, append this entry to [`hugo.toml`](hugo.toml).

   ```toml
   [[menus.main]]
   name = "Experience"
   pageRef = "/experience"
   weight = 10
   ```

## Add a menu section with child pages

1. Group related pages in a directory under `content/`. For a Projects section, use this structure.

   ```text
   content/
   └── projects/
       ├── _index.md
       ├── portfolio-site.md
       └── home-lab.md
   ```

2. Set `title = "Projects"` in the front matter of `content/projects/_index.md`. The underscore marks it as the section landing page at `/projects/`. Give each project its own title and Markdown body. Hugoplate lists the project pages on the landing page, and each child has its own URL, such as `/projects/portfolio-site/`.
3. Add a menu entry in [`hugo.toml`](hugo.toml) pointing to the section. Lower weights appear earlier in the menu.

   ```toml
   [[menus.main]]
   name = "Projects"
   identifier = "projects"
   pageRef = "/projects"
   weight = 20
   ```

4. To show a dropdown, add child entries with `parent = "projects"`, matching the parent entry’s `identifier`. In Hugoplate, adding children turns the parent into a dropdown label. An **All projects** child keeps the landing page reachable from the menu.

   ```toml
   [[menus.main]]
   name = "All projects"
   parent = "projects"
   pageRef = "/projects"
   weight = 10

   [[menus.main]]
   name = "Portfolio site"
   parent = "projects"
   pageRef = "/projects/portfolio-site"
   weight = 20
   ```

The folder structure determines page URLs. The menu entries determine which links appear in navigation. Add future project files under `content/projects/` and give them menu entries only if you want them in the dropdown.

## Publish a standalone file

1. Place the file under `static/`, using folders that match the URL you want. For example, `static/files/resume.pdf` will be served at `https://jstockley.com/files/resume.pdf`.
2. Run `npm run dev` and open the corresponding path on the local server to verify it. In Markdown, link to the example file with `[Résumé](/files/resume.pdf)`.
3. Commit the source file under `static/`. GitHub Pages serves these files publicly.

Standalone files can include PDFs, images, HTML, and other downloads. The existing [WebFinger file](static/.well-known/webfinger) is published at `/.well-known/webfinger`. CI checks that Hugo copies it byte for byte.

## Repository layout

| Path | Purpose |
| --- | --- |
| `content/` | Homepage and portfolio pages |
| `static/` | Public files Hugo copies as-is |
| `hugo.toml` | Site settings, theme options, and menus |
| `config/_default/module.toml`, `go.mod`, `go.sum` | Hugo module imports, pinned versions, and checksums |
| `data/theme.json` | Hugoplate theme data, including font settings |
| `package.json`, `package-lock.json`, `.npmrc` | Node.js pin, build scripts, Tailwind dependencies, and the npm release-age policy |
| `.github/workflows/hugo.yml` | Build checks and GitHub Pages deployment |
| `renovate.json` | Dependency update and lockfile maintenance policies |

Hugo generates `public/` and npm installs dependencies in `node_modules/`. Both directories are Git-ignored.

## CI, deployment, and dependency updates

Pull requests targeting `main` run the `Hugo build` check when opened, updated, or reopened. Pushes to `main` build and deploy the site. The workflow includes hidden files in the Pages artifact so paths such as `/.well-known/webfinger` are published. Under **Settings → Pages**, the publishing source is **GitHub Actions** and the custom domain is `jstockley.com`.

GitHub setup uses the [repository ruleset](.github/rulesets/main.json) and the [Renovate GitHub App](https://github.com/apps/renovate). After the workflow has reported `Hugo build` on GitHub, import the JSON under **Settings → Rules → Rulesets** to require a passing build on an up-to-date PR before merging. Enable the Renovate app for this repository to start dependency updates.

Renovate tracks the Node.js pin alongside the other dependencies and waits at least seven days after a release. Eligible non-major updates auto-merge after CI passes, and major updates require a manual merge. On the first day of each month (UTC), Renovate recreates `package-lock.json` and opens a PR when it changes. The seven-day policy in [`.npmrc`](.npmrc) also applies when npm resolves direct and transitive dependencies during local installs and lockfile recreation. Commit both the manifest and the lockfile when changing dependencies by hand.
