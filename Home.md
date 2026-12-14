# Sol Vettai (சொல் வேட்டை)

Sol Vettai is a Tamil word-hunt game. Find the hidden words by selecting Tamil letter tiles in sequence.

**Play:** [manisnow.github.io/solvettai](https://manisnow.github.io/solvettai/)

## Play the game

- Choose Easy, Medium, or Advanced from the start screen.
- Select adjacent letter tiles to form a word. Tap the last selected tile again or use the submit control to check it.
- Clear the selection to start over. Found words earn points shown for the selected level.
- Easy uses a 4×4 grid with no timer; Medium uses a 5×5 grid and a 90-second timer. Advanced is timed.
- Tile sounds and successful words play automatically.

## Letter sounds

The game includes 65 human-recorded Tamil letter sounds from the supplied Wikimedia Commons collection. When a recording exists for a tapped character, the game plays it; unavailable recordings or playback failures fall back to browser text-to-speech. Whole words use the browser's Tamil speech synthesis when supported.

The audio source list and attribution notes ship with the recordings in [`public/audio/manifest.json`](https://github.com/manisnow/solvettai/blob/main/public/audio/manifest.json) and [`public/audio/README.txt`](https://github.com/manisnow/solvettai/blob/main/public/audio/README.txt).

## Run locally

Requires Node.js and npm.

```bash
npm ci
npm run dev
```

Create a production build with:

```bash
npm run build
```

## Deployment

GitHub Actions deploys the site to GitHub Pages when changes are pushed to `main`. The workflow is [Deploy to GitHub Pages](https://github.com/manisnow/solvettai/actions/workflows/deploy-pages.yml). The Vite build uses the repository subpath on GitHub Actions so application files and audio load from the Pages URL.
