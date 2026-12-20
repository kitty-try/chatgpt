# Md Musa Haque — Research Portfolio (Version 2)

A responsive, static academic portfolio designed for GitHub Pages. The hero layout places a compact circular profile portrait on the left and an interactive animated wireframe research globe on the right.

## Run locally
Open `index.html` in a modern browser. For best results, use a local static server (for example `python -m http.server 8000`) and visit `http://localhost:8000`.

## Deploy to GitHub Pages
1. Create a GitHub repository and upload the contents of this folder.
2. Open **Settings → Pages**.
3. Select **Deploy from a branch**, choose `main` and `/ (root)`, then save.

## Update your content
- `index.html`: hero text, navigation, education, experience, achievements and contact details.
- `data.js`: skills and publication display data.
- `assets/profile.webp`: replace with an updated portrait, keeping the same filename.
- `assets/Md_Musa_Haque_CV.pdf`: replace with your latest CV, keeping the same filename.
- `styles.css`: colors, spacing, typography and responsive layouts.
- `app.js`: interactive research network and 3D-style globe animation.

## Globe details
The globe is rendered in Canvas with latitude/longitude wireframe curves, illuminated nodes, orbital rings, drag-to-rotate interaction and click ripple feedback. It is a visual 3D-style canvas effect and does not require WebGL or external libraries.

## Accuracy notes
The website uses the uploaded CV and supplied professional links. Citation totals and publication totals are not invented. The CV documents editorial board membership at two journals and peer-review counts across its listed venues; the award is transcribed from the CV. Confirm all publication metadata and publisher URLs against the publisher records before academic use.


## Final hero refinement
- Reduced the name typography so “Md Musa Haque” stays on one line at common desktop and mobile widths.
- Placed “Researcher, PhD Student” immediately beneath the name as a smaller subtitle.
- Preserved the circular profile portrait, interactive wireframe globe, six research-domain labels, links, CV download, and existing portfolio sections.


## Fresh rebuild notes
This release retains the CV, portrait, research sections, animated canvas globe, responsive layout, and GitHub Pages setup. The hero uses a compact one-line name with the “Researcher, PhD Student” subtitle directly below. Profile links now include inline vector brand marks for Google Scholar, LinkedIn, ORCID, and Web of Science; each icon is part of the local page and does not depend on a remote icon font.

### Update content
Edit `data.js` for skills and publication entries. Keep publication titles, author lists, years, venues, and publisher URLs tied to verified records; do not add unverified citation totals. Replace `assets/profile.webp` and `assets/Md_Musa_Haque_CV.pdf` when updating your portrait or CV.
