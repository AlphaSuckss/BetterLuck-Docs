# Better Luck Docs

The docs for [Better Luck](https://github.com/AlphaSuckss/BetterLuck), a NeoForge 1.21.1 mod that makes the Luck
attribute useful.

Read them at https://alphasuckss.github.io/BetterLuck-Docs/.

The site is a static [SvelteKit](https://svelte.dev/) app, built to plain HTML and published to GitHub Pages.

## Pages

Every page is a Markdown file in `src/content/`. The folder sets the sidebar section (`features/`, `compat/`, or the
top level for "Start here"), and the front matter sets the title, description and order. The settings tables in
`src/content/config.md` were generated from the mod's config classes, so update them when a setting changes.

## Develop

Requires Node 18 or newer.

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
npm run preview
```

`npm run build` indexes the pages (`scripts/build-index.js`) and writes the site to `build/`.

## Deploy

A push to `main` runs `.github/workflows/deploy.yml`, which builds the site and publishes it to GitHub Pages.

## License

MIT, like the mod. See [LICENSE](LICENSE).

The clover icon (`static/icon.png`, `static/icon32.png`) is `clover-fill` from
[Keyline Icons](https://github.com/keyline-icons/keyline-icons), MIT License, recoloured with a green gradient. Its
notice is in [LICENSE-keyline-icons.txt](LICENSE-keyline-icons.txt).
