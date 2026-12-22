# Installation and Deployment Guide

This guide covers local use and GitHub Pages deployment of **Rain Gun Field Simulator**. The application is a single standalone HTML file and requires no framework, package installation, database, or build step.

## 1. Requirements

### Direct use

- A current Chrome, Edge, Firefox, or Safari browser
- JavaScript enabled
- Canvas 2D support, enabled by default in supported browsers

### Optional local web server

Choose one:

- Python 3, or
- Node.js with npm/npx

A local server is recommended for the most consistent browser behavior, but it is not required for basic use.

## 2. Install from the ZIP Package

1. Download and extract `Rain-Gun-Field-Simulator-GitHub.zip`.
2. Open the extracted `Rain-Gun-Field-Simulator` folder.
3. Confirm that these files are present:

```text
index.html
README.md
INSTALL.md
docs/app-preview.png
docs/Rain-Gun-How-To.mp4
docs/Rain-Gun-Preview.gif
```

4. Open `index.html` in your browser, or start a local server using one of the methods below.

Do not move `index.html` into another folder unless you also preserve any files you want to access alongside it. The application itself does not depend on the media files.

## 3. Run Locally

### Option A — Open the HTML file

1. Locate `index.html` in the extracted folder.
2. Double-click it, or right-click and choose your browser.
3. Complete the guided setup that appears before planning.

### Option B — Python web server

Open a terminal in the application folder and run:

```bash
python3 -m http.server 8080
```

On Windows, if `python3` is unavailable, try:

```bash
python -m http.server 8080
```

Open:

```text
http://localhost:8080
```

Stop the server with `Ctrl+C` in the terminal.

### Option C — Node.js web server

Open a terminal in the application folder and run:

```bash
npx serve .
```

Follow the local URL printed in the terminal. The first run may download the `serve` utility and therefore requires internet access. The simulator itself works offline afterward.

## 4. Upload to GitHub

### Using the GitHub website

1. Sign in to GitHub and create a repository.
2. Open **Add file → Upload files**.
3. Upload `index.html`, `README.md`, `INSTALL.md`, and the `docs` folder.
4. Commit the files to the default branch.

### Using Git on the command line

From the extracted application folder:

```bash
git init
git add .
git commit -m "Add rain gun field simulator"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
git push -u origin main
```

Replace `YOUR-USERNAME` and `YOUR-REPOSITORY` with your GitHub details.

## 5. Enable GitHub Pages

1. Open the repository on GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Select `main` and `/ (root)`.
5. Click **Save**.
6. Wait for deployment, then open the URL shown in the Pages section.

The site URL normally follows this pattern:

```text
https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/
```

No custom GitHub Actions workflow is needed because the app is plain HTML, CSS, and JavaScript.

## 6. Update an Existing Deployment

Replace `index.html` with the newer version, then commit and push:

```bash
git add index.html README.md INSTALL.md docs
git commit -m "Update rain gun simulator"
git push
```

GitHub Pages will redeploy automatically. If the old page appears, wait for deployment to finish and perform a hard refresh:

- Windows/Linux: `Ctrl+F5`
- macOS: `Cmd+Shift+R`

## 7. Tutorial Media

- Open `docs/Rain-Gun-How-To.mp4` for the one-minute guided demonstration.
- Open `docs/Rain-Gun-Preview.gif` for a short animated overview.
- Open `docs/app-preview.png` for a static application preview.

These files are documentation assets. Removing them will not affect simulator operation, but their links in `README.md` will no longer work.

## 8. Troubleshooting

### The setup form does not respond

Use a supported current browser and enable JavaScript. Avoid opening the file in a document previewer; open it in an actual web browser.

### The page works locally but not on GitHub Pages

- Confirm `index.html` is in the repository root, not inside an extra nested folder.
- Confirm GitHub Pages is deploying from the correct branch and `/ (root)`.
- Check the repository's Actions or Pages deployment status.

### The automatic planner cannot reach full coverage

The selected constraints may make full coverage geometrically impossible. Try one or more of these:

- Allow both side boundaries or positions anywhere on land.
- Use automatic position count instead of a small fixed count.
- Increase throw radius within your equipment's real operating range.
- Add or reposition a gun manually.

The planner reports the best available coverage and boundary warnings rather than claiming an invalid plan is complete.

### Polygon drawing is incomplete

Add at least three separated vertices, then click the first vertex again or choose **Close polygon**. Use **Rectangle** to leave custom polygon mode.

### The layout does not change after editing

Select the correct position in **Position to edit**. Changes apply immediately. Use **Reset run** if you want to restart the animation from the first position.

## 9. Field Safety Check

The simulator uses geometric estimates. Verify final positions and arcs against real rain-gun specifications, available pump pressure and flow, friction losses, elevation, wind, pipe capacity, crop requirements, and site hazards before installation or operation.
