# Interactive Portfolio

A mobile-friendly portfolio for [Srinivasan Venkatesan](https://github.com/Srinivasan1008), combining professional experience, interactive frontend work, and digital artwork.

## Live site

- **GitHub Pages:** https://srinivasan1008.github.io/Interactive_Portfolio/
- **Repository:** https://github.com/Srinivasan1008/Interactive_Portfolio

## Features

- Responsive portfolio for mobile, tablet, and desktop screens
- Professional profile, work experience, education, and recognition
- **Binary Orbit**, a canvas arcade game with touch and keyboard controls, sound, haptics when supported, and a locally stored leaderboard
- Digital-art gallery linking to Instagram posts
- Web Share and email-copy actions
- Dark, accessible, Tailwind-based visual design

## Run locally

There is no build step or package installation for the current static site.

```sh
git clone https://github.com/Srinivasan1008/Interactive_Portfolio.git
cd Interactive_Portfolio
python3 -m http.server 8000
```

Open `http://localhost:8000`.

Clipboard, sharing, haptics, audio, and Instagram embedding vary by browser and device. Some features require an internet connection.

## Deployment

The project is deployed with GitHub Pages. Changes pushed to `main` are published through the repository's Pages configuration.

## Project structure

```text
.
├── index.html   # Portfolio markup, styling, and interactive behavior
├── 16251.jpg    # Profile image
└── README.md
```

## Data and privacy

- The arcade leaderboard and custom avatar are stored in the visitor's browser using `localStorage`.
- Data is not sent to a server or shared across devices.
- Clearing site data removes the saved avatar and leaderboard.
- Instagram embeds and external social links are controlled by third-party services.

## Contributing

Suggestions and bug reports are welcome through GitHub Issues. For a proposed content or code change, create a focused pull request with screenshots or a short test summary.

## License

No license is currently specified. Contact the repository owner before reusing the site's content, code, or artwork.
