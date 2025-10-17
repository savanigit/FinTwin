# Deploying this static site (index.html)

This project is a static site (just `index.html`). Here are three easy ways to deploy it so it’s publicly accessible.

## Option A — GitHub Pages (free)

Prerequisites: Git installed, GitHub account, a new empty GitHub repo created (don’t add README/license).

1) Push your folder to GitHub (PowerShell on Windows):

```powershell
# Go to your project folder
cd "c:\Users\Sau\OneDrive\Desktop\prototype"

# Initialize git (if not already)
git init

# Commit files
git add .
git commit -m "Initial commit"

# Set default branch to main
git branch -M main

# Replace with your repo URL (HTTPS)
# Example: https://github.com/<your-username>/<your-repo>.git
git remote add origin <YOUR_REPO_HTTPS_URL>

git push -u origin main
```

2) Enable GitHub Pages:
- On GitHub: Repo → Settings → Pages.
- Build and deployment → Source: "Deploy from a branch".
- Branch: `main`, Folder: `/ (root)` → Save.
- Wait ~1–3 minutes for the first build.

Your site will be available at:
- Project site: `https://<username>.github.io/<repo>/`
- If you want a user/organization site: name the repo `<username>.github.io` and the site will be at `https://<username>.github.io/`.

To update the site later: commit changes and `git push` to `main`.

## Option B — Netlify (drag-and-drop or Git)

1) Sign in at https://app.netlify.com/.
2) Quick deploy: On the Sites page, drag the entire `prototype` folder into the "Drag and drop your site output folder here" area. Netlify will deploy immediately and give you a URL.
3) (Recommended) Continuous deployment: Click "Add new site" → "Import an existing project", connect your GitHub repo, and deploy from `main`.

Custom domains: In your site → Domain settings, add your domain and follow the DNS instructions.

## Option C — Vercel (Git or CLI)

- Git import (easiest): Create a GitHub repo with this folder. In https://vercel.com/new, import the repo. Vercel will detect a static site and deploy it.
- CLI:

```powershell
# Install once (requires Node.js)
npm i -g vercel

# From your project folder
cd "c:\Users\Sau\OneDrive\Desktop\prototype"
vercel
```

Follow the prompts; Vercel will create a project and deploy. Subsequent `vercel --prod` publishes a production version.

## Local preview (optional)

- Double-click `index.html` to open in a browser, or
- Use VS Code + the "Live Server" extension for a quick local server.

## Troubleshooting

- 404s on GitHub Pages: Ensure Pages is set to deploy from `main` with Folder `/ (root)` and that `index.html` exists at the repo root.
- Assets not loading: Check that all file paths in `index.html` are relative (e.g., `./styles.css`, `./image.png`).
- OneDrive path issues: If Git has trouble with OneDrive, consider moving the project to a non-synced folder (e.g., `C:\projects\prototype`).

## Next steps

- Add a `README.md` (this file) to your repo so others know how to run/deploy.
- Add a custom domain via your chosen host (DNS + host configuration).
- Set up continuous deployment by connecting your Git repo to the host.
