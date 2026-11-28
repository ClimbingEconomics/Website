# Climbing Economics website (Quarto + GitHub Pages)

## Run it locally
1. Install Quarto: https://quarto.org/docs/get-started/ (RStudio already bundles it).
2. In this folder, run `quarto preview`. It opens in your browser and reloads when you save.

## Publish (free)
1. Create a GitHub repo (e.g. `climbingeconomics-site`) and push this folder to `main`.
2. Run `quarto publish gh-pages` once. This creates the `gh-pages` branch.
3. In the repo, go to **Settings → Pages**, set Source to **Deploy from a branch: `gh-pages` / root**.
4. From then on, every push to `main` rebuilds the site via `.github/workflows/publish.yml`.

## Custom domain
- `CNAME` contains `climbingeconomics.com`. Change it if you use a different domain.
- At your domain registrar, add:
  - Apex domain: four `A` records → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
  - `www`: `CNAME` → `YOUR-GITHUB-USERNAME.github.io`
- In **Settings → Pages**, enter the domain and tick **Enforce HTTPS**.
- If your email is on this domain, **don't touch the MX records**.

## To-dos before going live
- Search for `TODO` / `YOUR-` and fill in your LinkedIn, GitHub and Substack URLs. The Substack URL lives once in `_variables.yml`.
- Replace the placeholder projects in `portfolio.qmd` with real ones.
- Replace the placeholder posts in `substack-posts.yml` with real Substack posts.
- Add `images/profile.jpg` (square) and uncomment it in the About section of `index.qmd`.

## Editing
- Pages: `index.qmd` (Home, including About and services), `substack.qmd`, `portfolio.qmd`, `contact.qmd`. Navigation lives in `_quarto.yml`.
- Colours and fonts are at the top of `styles.scss` (beige `#fcf5ed` background, navy `#374e7e` navbar/accents).
- Logo: `images/logo.svg` (navy, used on the page and as favicon) and `images/logo-white.svg` (navbar).
- New Substack post: add an entry to `substack-posts.yml` (title, path = post URL, date, description).
- Preview locally with `quarto preview`. Stop the preview before running `quarto render`, or the two can clash.
