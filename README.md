# Interactive Portfolio

A mobile-friendly portfolio for Srinivasan Venkatesan, combining professional experience, interactive frontend work, and digital artwork.

## Features

- Professional profile, experience, education, and recognition
- **Binary Orbit**, a small canvas arcade game with keyboard/touch controls, sound, haptics where supported, and a locally stored leaderboard
- Digital-art gallery linking to Instagram posts
- Share and email-copy actions
- Responsive layout styled with Tailwind CSS via CDN

## Run locally

This is a static site; there is no build step or package installation.

1. Clone the repository.
2. Open `index.html` in a browser, or serve the folder locally:

   ```sh
   python3 -m http.server 8000
   ```

3. Visit `http://localhost:8000`.

Some features rely on browser APIs or third-party services. Clipboard, audio, and sharing behavior can vary by browser, and Instagram embeds require an internet connection.

## Deployment

The site is configured for GitHub Pages. In the repository, open **Settings → Pages** to confirm the published source and view the deployment URL. Changes pushed to the configured source branch are published by Pages.

## Project structure

```text
.
├── index.html   # Portfolio markup, styling, and interactive behavior
├── 16251.jpg    # Profile image
└── README.md
```

## Notes

The arcade leaderboard and custom avatar are stored in the visitor's browser using `localStorage`; they are not shared across devices or visitors. The gallery embeds and external links are provided by third-party services.

## License

No license is currently specified. Contact the repository owner before reusing the site's content or artwork.