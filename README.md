# jeremy-mccarty.github.io

Personal portfolio site at <https://jeremymccarty.me> (see `CNAME`). One static page built with [Astro](https://astro.build) and Tailwind CSS.

## Content

All content is hardcoded in `src/pages/index.astro`: no build-time fetching.

- Sidebar: bio, work history, ArtStation / GitHub / LinkedIn links, light/dark toggle (saved in `localStorage`).
- Featured Work: thumbnail strip linking to ArtStation projects.
- Small Things and Projects: repo cards for selected GitHub projects.

To update the site, edit the arrays at the top of `index.astro` (`artStrip`, `smallThings`, `projects`) and add images under `public/`.

## Develop

Requires Node 20.

```sh
npm install
npm run dev       # local dev server
npm run build     # static output to dist/
npm run preview   # serve dist/ locally
```

## Deploy

Pushes to `main` run `.github/workflows/deploy.yml`, which builds and publishes `dist/` to GitHub Pages.

## Layout

- `src/pages/index.astro`: page markup, data and styles
- `src/styles/global.css`, `tailwind.config.cjs`: shared styling
- `public/`: favicons, avatar, art thumbnails

## License

MIT, see `LICENSE`.
