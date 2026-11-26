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
- Search for `TODO` / `YOUR-` and fill in your LinkedIn, GitHub and Substack URLs.
- Add `images/profile.jpg` (square) and uncomment it in `about.qmd`.
- Check the services wording, especially anything that hints at client work.
- Delete `writing/example-post.qmd`, or remove its `draft: true` line to publish it.

## Editing
- Pages are the `.qmd` files (Markdown). Navigation lives in `_quarto.yml`. Colours and fonts are in `styles.scss`.
- To add a post, create `writing/my-post.qmd` with `title`, `date` and `categories` front matter.
