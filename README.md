# GCETTS Engineering Drawing Studio

An interactive, browser-based engineering drawing learning tool covering Sheet 6 (Sections of Solids) and Sheet 7 (Surface Developments).

## Features

- Sheet 6: Sections of Solids (Q1–Q8)
- Sheet 7: Surface Developments (Q1–Q10)
- Question selector
- Animated, step-by-step construction demonstrations
- Playback controls and adjustable speed (0.25x–3x)
- Timeline scrubber and step navigation
- Zoom in, zoom out, and fit-to-screen controls
- Measurement tool for distances and angles
- Custom section/development generator
- Export drawing sheets as PNG
- Step explanations and construction timeline

## Technology

- HTML5
- CSS3
- Vanilla JavaScript
- HTML5 Canvas

No build tools, package installation, or external JavaScript libraries are required by the supplied application.

## Run locally

1. Download or clone this repository.
2. Open `index.html` in a modern web browser.
3. The application should load directly.

For a local development server, you can also use the VS Code **Live Server** extension and choose **Open with Live Server** on `index.html`.

## Publish with GitHub Pages

1. Push the project files to a GitHub repository.
2. Open the repository on GitHub.
3. Select **Settings**.
4. Open **Pages** in the sidebar.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select the `main` branch and the `/ (root)` folder.
7. Click **Save**.
8. Wait for GitHub Pages to deploy the site. The published URL will appear in the Pages section.

The entry file must be named `index.html` and must be in the selected publishing folder.

## Repository structure

```text
gcetts-engineering-drawing-studio/
├── index.html
├── README.md
└── .gitignore
```

## Keyboard controls

- `Space`: Play or pause the drawing animation
- `Right Arrow`: Move forward through the timeline
- `Left Arrow`: Move backward through the timeline

## Notes

- This is a static front-end application; it does not require a backend server.
- GitHub Pages hosting is suitable for this project.
- If you add images, fonts, or other assets later, place them in clearly named folders (for example, `assets/`) and update their paths in `index.html`.
- Consider adding a license only after deciding what reuse permissions you want to grant.

## Author

Add your name, course, institution, and contact or profile link here if you want them displayed publicly.
