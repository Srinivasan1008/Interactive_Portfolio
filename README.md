# Srinivasan Venkatesan — Portfolio

Personal portfolio for Srinivasan Venkatesan, bringing together professional experience, selected engineering work, interactive experiments, and digital art.

> **Portfolio:** [srinivasan1008.github.io/Interactive_Portfolio](https://srinivasan1008.github.io/Interactive_Portfolio/) · **Source:** [GitHub repository](https://github.com/Srinivasan1008/Interactive_Portfolio)

## About

This static site is a personal introduction and portfolio. It presents career history, education, recognition, an interactive browser game, and a digital-art gallery. It is designed to work across desktop and mobile screen sizes and is hosted on GitHub Pages.

## Features

- Responsive portfolio layout and professional profile
- Career history, education, and recognition
- **Binary Orbit**, a canvas arcade game with touch and keyboard controls
- Browser-local leaderboard and optional locally saved avatar
- Digital-art gallery linking to the artist's Instagram posts
- Share and email-copy actions where supported by the browser

Some browser APIs require a secure context, user permission, or a supported device. The leaderboard and custom avatar use the visitor's browser storage and are not synced between devices.

## Technology

- HTML, CSS, and vanilla JavaScript
- Tailwind CSS loaded from its CDN
- Canvas 2D for the arcade game
- Browser APIs including `localStorage`, Web Share, Clipboard, Web Audio, and Vibration where available
- Google Fonts and Instagram embeds are external services currently referenced by the page
- GitHub Pages for static hosting

## Run locally

No package installation or build step is currently required.

```bash
git clone https://github.com/Srinivasan1008/Interactive_Portfolio.git
cd Interactive_Portfolio
python3 -m http.server 8000
```

Open <http://localhost:8000>. A local HTTP server is recommended over opening the HTML file directly because some browser features require an HTTP(S) origin.

## Deploy with GitHub Pages

1. Push the site files to the repository's `main` branch.
2. In GitHub, open **Settings → Pages** and check the configured publishing source. If using **Deploy from a branch**, select `main` and the folder containing `index.html` (usually `/(root)`).
3. Save the settings and wait for the Pages deployment to complete.
4. Check the deployment URL shown on the Pages settings page. The current published URL is <https://srinivasan1008.github.io/Interactive_Portfolio/>.

If the repository uses a GitHub Actions workflow for Pages, follow that workflow's source and deployment configuration instead of changing the branch-based settings.

## Repository structure

```text
.
├── index.html    # Current page, inline styles and JavaScript
├── 16251.jpg     # Profile image path (currently a 2-byte placeholder, not a usable photo)
├── README.md
├── robots.txt
└── sitemap.xml
```

The page currently keeps its styling and behavior in `index.html`; separating those into dedicated files is a future maintenance improvement.

## Content and assets to complete

- Replace `16251.jpg` with an authorized, optimized professional headshot. The current tracked file is only 2 bytes, so it is not a valid usable image. Verify dimensions and file size after adding the actual image.
- Add a résumé PDF only when the owner supplies the approved file; then link it with a clearly named download action.
- Add three to five project case studies with accurate problem statements, personal contributions, technology, verifiable outcomes, screenshots, and demo/source links. No project details or evidence have been invented in this repository update.
- Add local artwork assets and meaningful alt text only after the owner supplies or approves the images and descriptions.
- Review employment metrics and titles for accuracy and permission to publish, especially information that may be employer-confidential.
- Add a favicon and social preview image after approved artwork is available.

## Maintenance

- Keep public claims factual, attributable to individual contributions, and cleared for publication.
- Test navigation and game controls with keyboard, touch, and a narrow viewport after page changes.
- Check browser console/network errors and verify image dimensions and asset sizes before publishing.
- Test the published GitHub Pages URL after changes; allow for deployment propagation.
- Keep third-party embeds and CDN dependencies intentional, and document them when they affect privacy or availability.

## License

No license has been specified. Unless a license is added, do not assume that the site's code, text, or artwork is licensed for reuse. Contact the repository owner for permission.

## Contributing

For suggestions, open a GitHub Issue. For code changes, submit a focused pull request with a concise test summary and screenshots when visual behavior changes. Do not include private or employer-confidential material.
