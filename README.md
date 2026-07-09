# Time Series Notes — MkDocs Site

A small MkDocs site (Material theme) containing a worked numerical example of time series decomposition and forecasting, plus a resources page.

## Contents

```
.
├── mkdocs.yml                     # Site configuration
├── requirements.txt                # Python dependencies
├── docs/
│   ├── index.md                    # Homepage
│   ├── time-series-example.md      # Main worked example
│   ├── resources.md                # Resource/reference list
│   └── javascripts/
│       └── mathjax.js              # MathJax config for LaTeX rendering
└── .github/workflows/deploy.yml    # Auto-deploy to GitHub Pages on push to main
```

## 1. Local setup

```bash
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## 2. Preview locally

```bash
mkdocs serve
```

Open **http://127.0.0.1:8000** in your browser. The site live-reloads as you edit files in `docs/`.

## 3. Publish to GitHub Pages

There are two ways to publish this as `https://<your-username>.github.io/<repo-name>/`.

### Option A — Automatic (recommended)

The included GitHub Actions workflow (`.github/workflows/deploy.yml`) builds and deploys the site automatically every time you push to `main`.

1. Create a new GitHub repository and push this project to it:
   ```bash
   git init
   git add .
   git commit -m "Initial MkDocs site"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<repo-name>.git
   git push -u origin main
   ```
2. In your repo on GitHub, go to **Settings → Pages**, and under **Build and deployment → Source**, select **Deploy from a branch**, then choose the **`gh-pages`** branch (created automatically after the first workflow run) and the **`/ (root)`** folder.
3. Push again (or re-run the workflow from the **Actions** tab) if the `gh-pages` branch doesn't appear yet — it's created the first time the workflow runs successfully.
4. Your site will be live at `https://<your-username>.github.io/<repo-name>/`.

### Option B — Manual deploy from your machine

```bash
mkdocs gh-deploy --force
```

This builds the site and pushes it directly to the `gh-pages` branch of the current repo's `origin` remote.

## 4. Before you publish — update these placeholders

In `mkdocs.yml`, replace:
- `<username>` and `<repo>` in `repo_url` and `edit_uri`
- Optionally uncomment and set `site_url` to `https://<username>.github.io/<repo>/`

If you want this to be your **profile page** site (`https://<username>.github.io`, no repo path), name the GitHub repository exactly `<username>.github.io` and deploy from its `main`/`gh-pages` branch as described above — GitHub Pages will serve it at the root domain instead of a subpath, and you can leave `site_url` as just `https://<username>.github.io/`.

## 5. Adding new pages

1. Add a new Markdown file under `docs/`.
2. Add an entry for it in the `nav:` section of `mkdocs.yml`.
3. Push to `main` — the site rebuilds and redeploys automatically.
