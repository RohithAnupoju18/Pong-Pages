# Simple Pong (GitHub Pages)

This repo contains a small Pong game (HTML/CSS/JS) intended to be hosted as a static site via GitHub Pages.

Play:
- Left paddle: mouse or Arrow Up/Down
- Right paddle: CPU
- First to 10 wins

Publishing
1. Push these files to the `main` branch.
2. The included GitHub Actions workflow will automatically publish the site to GitHub Pages.
3. After the first successful workflow run, your site will be published at:
   `https://<OWNER>.github.io/<REPO>/`

Quick local commands (replace OWNER/REPO where necessary):

```bash
git init
git add .
git commit -m "Initial Pong site"
git branch -M main
git remote add origin https://github.com/OWNER/REPO.git
git push -u origin main
```

Or create & push with the GitHub CLI:

```bash
gh repo create OWNER/REPO --public --source=. --remote=origin --push
```

Notes
- If you want to serve from `/docs` or use a different branch, adjust the workflow or Pages settings.
- To use a custom domain, add a `CNAME` file or set the Pages custom domain in repository settings.