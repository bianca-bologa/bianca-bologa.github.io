# Bianca Bologa portfolio

My product portfolio website, built to work with GitHub Pages.

## Files

- `index.html`: the whole page (styles and text)
- `assets/`: portrait, the three game recordings and their preview images, and the case-study screenshots
  - `portrait.jpg`
  - `prize-pinball-betfair.mp4` and `.jpg`
  - `wonder-wheel-paddy-power.mp4` and `.jpg`
  - `prize-machine-sky-vegas.mp4` and `.jpg`
  - `shot-wonder-wheel.jpg`, `shot-prize-machine.jpg`, `shot-prize-pinball.jpg` and `shot-ai-backlog.jpg`: the screenshots in the case studies
- `.nojekyll`: tells GitHub Pages to serve the files as they are

Keep `index.html` and the `assets` folder side by side: the page loads the photo and videos from `assets/`.

## Publish on GitHub Pages

1. Sign in to GitHub and create a new **public** repository called `YOUR-USERNAME.github.io`
   (use your own GitHub username, for example `biancabologa.github.io`).
2. On the new repository page, choose **Add file > Upload files**.
3. Drag in everything inside this folder (`index.html`, `README.md`, `.nojekyll` and the `assets` folder), then click **Commit changes**.
   On a Mac, press Cmd + Shift + . in Finder to see the hidden `.nojekyll` file.
4. Go to **Settings > Pages**. Under "Build and deployment", set Source to **Deploy from a branch**, pick the `main` branch and the `/ (root)` folder, then click **Save**.
5. After a minute or two the site is live at `https://YOUR-USERNAME.github.io`. Put that link on your CV and LinkedIn.

## Update the site later

Upload the new `index.html` (and any new files in `assets/`) the same way. GitHub replaces the old files, and the site updates within a few minutes.

## With Git instead (optional)

```bash
cd ~/Desktop/bianca-bologa-portfolio
git init
git add .
git commit -m "Portfolio site"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-USERNAME.github.io.git
git push -u origin main
```
