# Anshul Gola — Portfolio

Interactive pixel-room portfolio (UI/UX Designer & Product Designer).
Single-file static site: everything (video, images, fonts via Google Fonts) lives in `index.html`.

## Publish with GitHub Pages

### Option A: upload in the browser (no Git needed)
1. On GitHub click **New repository**. Name it `anshul-portfolio` (or `<your-username>.github.io` for a root site). Set it to **Public**.
2. Click **uploading an existing file**, drag in `index.html` and `.nojekyll`, then **Commit changes**.
3. Go to **Settings → Pages**. Under **Build and deployment** choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
4. After about a minute your site is live at `https://<your-username>.github.io/anshul-portfolio/`.

### Option B: command line
```bash
cd anshul-portfolio            # the folder containing index.html
git init
git add .
git commit -m "Add portfolio"
git branch -M main
git remote add origin https://github.com/<your-username>/anshul-portfolio.git
git push -u origin main
```
Then enable Pages as in step 3 above.

### Option C: GitHub CLI
```bash
gh repo create anshul-portfolio --public --source=. --remote=origin --push
gh api -X POST repos/<your-username>/anshul-portfolio/pages -f "source[branch]=main" -f "source[path]=/"
```

## Updating later
Replace `index.html`, then `git add . && git commit -m "Update" && git push`.
