# Devaraj Durairaj — Personal Resume Site

A modern, single-page portfolio resume (HTML/CSS/vanilla JS, no build step),
ready to publish on GitHub Pages — just like `username.github.io`.

## Files
- `index.html` — content & structure
- `styles.css` — theme, layout, responsive design
- `script.js` — nav, mobile menu, scroll reveal

## Preview locally
Open `index.html` directly in a browser, or run a tiny server:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy to GitHub Pages (username.github.io)
This publishes at `https://<your-username>.github.io`.

1. Create a new **public** repo on GitHub named **`<your-username>.github.io`**
   (use your exact GitHub username, all lowercase).
2. From this folder, push the files:

   ```bash
   git init
   git add .
   git commit -m "Initial resume site"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<your-username>.github.io.git
   git push -u origin main
   ```

3. In the repo on GitHub: **Settings → Pages → Build and deployment**,
   set **Source = Deploy from a branch**, **Branch = `main` / `root`**, Save.
4. Wait ~1 minute, then visit `https://<your-username>.github.io`.

### Alternative: project page
To host under an existing repo instead (e.g. `github.com/<user>/resume`),
push there and enable Pages the same way — it publishes at
`https://<user>.github.io/resume`.

## Editing content
All text lives in `index.html` under clearly labelled sections
(`hero`, `about`, `experience`, `skills`, `education`, `contact`).
Colors and fonts are CSS variables at the top of `styles.css` (`:root`).
