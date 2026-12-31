# Iceland Animation

A landing page where a plane flies across the screen and reveals an Icelandic landscape as you scroll.

**[Live demo](https://mykhailo-wdev.github.io/iceland-animation/)**

![Plane flying across the screen and revealing an Icelandic valley](docs/preview.jpg)

## How it works

- **Scroll reveal:** a fixed layer with the plane moves sideways by the scroll distance and uncovers the photo behind it.
- **Wave text:** two copies of the word are stacked, one outlined and one filled. The filled copy is cut with an animated `clip-path`.
- **Photo inside text:** `background-clip: text` shows the landscape through the letters.
- **No animation library:** only Vue and CSS.

## Tech stack

Vue 3 (Composition API), TypeScript, SCSS, Vite

## Run locally

Requires Node.js 20.19+ or 22.12+.

```bash
git clone https://github.com/mykhailo-wdev/iceland-animation.git
cd iceland-animation
npm install
npm run dev
```

`npm run build` checks types and creates a production build. Each push to `main` deploys the site to GitHub Pages.
