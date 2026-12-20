# Azeem Ali — Data Engineering Portfolio

A standalone static portfolio built with HTML, CSS, and JavaScript. No build step or backend is required.

## Run locally

From this directory, run `python3 -m http.server 8000` and visit `http://localhost:8000/`. You can also open `index.html` directly.

The selected design is the primary page at `index.html`. The previous design and earlier alternative copy are retained locally and excluded from the repository. The primary page links to the current résumé at `alternative/Azeem-Ali-Resume.pdf`.

## Publish on GitHub Pages

After reviewing the content and the résumé for public sharing, create a repository in Azeem's GitHub account. Add `index.html`, `styles.css`, `script.js`, `favicon.svg`, and `alternative/Azeem-Ali-Resume.pdf` to the corresponding paths in its root. Push the default branch, then select **Settings → Pages → Deploy from a branch**, choose the default branch and `/ (root)`, and save. GitHub Pages will show the published URL in the Pages settings. All site paths are relative, so a project-site subpath also works.

The résumé opens in a new tab and includes personal contact details. The original DOCX and earlier PDFs remain locally. The contact form opens the visitor's email application; it does not send data to a server. No LinkedIn, GitHub, or project links are included until verified links are supplied.

Update the page content in `index.html`, styling in `styles.css`, and interactions in `script.js`. Keep the résumé filename and links in sync if the document is replaced.
