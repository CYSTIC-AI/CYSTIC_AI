# AI Scroll Website

Responsive React + Vite companion website for AI Scroll. In the full project, it reads the shared catalog from `../data/tools.json` and uses the locally bundled provider mark images in `public/brands/` where available.

## Run locally

```sh
npm install
npm run dev
```

Open the local URL printed by Vite (normally `http://localhost:5173`).

## Production build

```sh
npm run build
npm run preview
```

Deploy the generated `dist/` folder to a static hosting provider. The website stores its bookmarks, history, custom tools and theme in the current browser's `localStorage`; there is no cloud sync included.

Some AI services block iframe embedding. The Browser view includes a new-tab fallback for those providers. Google OAuth is not enabled until OAuth credentials and a backend are configured.
