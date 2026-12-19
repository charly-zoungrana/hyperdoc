# Charly Zoungrana — Professional Hyperdoc

Standalone, responsive hyperdoc site. It is kept separate from the `Portfolio-Lyrach` repository and can be published as its own GitHub Pages site.

## Preview locally

Open `index.html` in a browser. For a local web server, run this from this directory:

```powershell
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Publish as a separate GitHub Pages site

1. Create a new GitHub repository for the hyperdoc.
2. Copy the contents of this folder (`index.html`, `styles.css`, `script.js`, `README.md`, and `assets/`) into that repository's root.
3. Commit and push the files to GitHub.
4. In the repository, open **Settings → Pages**, choose **Deploy from a branch**, select the `main` branch and `/ (root)`, then save.
5. Open the Pages URL shown by GitHub after deployment.

The site uses relative paths for its local PDFs, image, and videos, so keep the `assets` directory alongside `index.html`. The portfolio and LinkedIn links open their existing external pages.

## Content to check before publishing

- The video résumé currently runs for about 1 minute 12 seconds. If the assignment requires a maximum of 1 minute, replace `assets/videos/video-resume.mp4` with a shortened export before publishing.
- Confirm the job announcement is still available on LinkedIn and that the attached CV and cover letter are the final versions.
