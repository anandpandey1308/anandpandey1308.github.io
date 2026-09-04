# anandpandey1308.github.io

Personal portfolio for Anand Pandey — Senior Software Engineer. Single static page, no build step.

## Deploy on GitHub Pages (free)

1. Create a new **public** repo on GitHub named exactly `anandpandey1308.github.io` (this exact name gives you a live site at `https://anandpandey1308.github.io` with no extra config — a different repo name works too, just under `https://anandpandey1308.github.io/<repo-name>`).
2. Add `index.html` (from this folder) to the repo — either drag-and-drop it in the GitHub web UI ("Add file" → "Upload files"), or via git:
   ```
   git init
   git add index.html README.md
   git commit -m "Add portfolio site"
   git branch -M main
   git remote add origin https://github.com/anandpandey1308/anandpandey1308.github.io.git
   git push -u origin main
   ```
3. In the repo, go to **Settings → Pages**.
4. Under "Build and deployment", set **Source** to "Deploy from a branch", branch `main`, folder `/ (root)`. Save.
5. Wait 1–2 minutes, then visit `https://anandpandey1308.github.io` (or the URL GitHub shows on that settings page).

## Updating the site

Edit `index.html` and push to `main` — GitHub Pages redeploys automatically within a minute or two.

## Custom domain (optional)

If you buy a domain later, add it under Settings → Pages → Custom domain, and create the DNS records GitHub shows you. Nothing else in this project needs to change.
