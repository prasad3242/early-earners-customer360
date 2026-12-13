# ICICI Bank – Early Earners 3D Experience

An interactive, responsive 3D diorama inspired by the supplied Early Earners exhibition photograph. Built with Three.js and designed for GitHub Pages.

## Feedback form entry gate
- Visitors see the Team 1 / Batch 21 / Section D Google feedback form before the 3D exhibition.
- The page embeds the respondent form URL (`/viewform`), not the form editor URL (`/edit`).
- After submitting, visitors return to the page and tap **I've submitted feedback — View 3D model**.
- The website cannot verify a submission made inside the cross-origin Google Forms iframe. The continue button is a user-confirmation step, not a technical submission check.
- For a direct link after submission, open the Google Form editor → Settings/Presentation → Confirmation message and add your published GitHub Pages URL there. Google Forms does not provide a reliable automatic redirect to an external site after submission.

## Features
- Drag to orbit, scroll/pinch to zoom, and pan controls
- Front, top, reset and auto-rotate camera controls
- Clickable Rahul, relationship manager, bank, milestone signs, savings display and banking product board
- Age 23, 27, 30, 33 and 35 milestone selector
- Adjustable illustrative salary and savings target
- Product information links to official ICICI group websites
- Responsive layout for desktop and mobile

## Run locally
Because this uses JavaScript modules, run it from a local web server (not by opening the HTML file directly). For example:

```bash
python -m http.server 8000
```

Then open http://localhost:8000.

## Publish with GitHub Pages
1. Create a **public** GitHub repository.
2. Upload `index.html`, `README.md`, and optionally `reference-photo.jpg` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then Save.
6. Wait for GitHub Pages to publish the site. The URL will be `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`.

## Notes
- Three.js is loaded from jsDelivr, so the first page load requires an internet connection.
- The physical model's unseen sides are an original creative interpretation because only a front-view photograph was supplied.
- This is an independent educational project, not an official ICICI Bank website. Product features, eligibility, rates, fees and availability can change. Verify current details with official providers before relying on them.
