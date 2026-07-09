# Albert Alcalde — static GitHub Pages site

This is a simple static academic homepage for Albert Alcalde. It is ready to deploy with GitHub Pages.

## Files

- `index.html` — page content and links
- `style.css` — responsive visual design
- `.nojekyll` — tells GitHub Pages to publish files exactly as provided

## Deploy on GitHub Pages

1. Create a public GitHub repository named `albertalcaldezafra.github.io`.
2. Upload `index.html`, `style.css`, and `.nojekyll` to the repository root.
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/root`.
6. Save. The page should appear at `https://albertalcaldezafra.github.io/` after the deployment finishes.

## Command-line deployment

```bash
git init
git add index.html style.css .nojekyll README.md
git commit -m "Create static academic homepage"
git branch -M main
git remote add origin https://github.com/albertalcaldezafra/albertalcaldezafra.github.io.git
git push -u origin main
```

## Notes

The page uses a generated initials avatar instead of copying a profile photo from another site. Replace the avatar block in `index.html` with an image if you have a photo you are allowed to publish.

The content is intentionally static. Publications can be updated manually, or later generated from BibTeX/FAU-CRIS/ORCID data.
