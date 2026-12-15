# Voltix — Electronics Store

A bilingual (Arabic/English), responsive React + Vite storefront starter.

## Run locally
```bash
npm install
npm run dev
```

## Production build
```bash
npm run build
```
Vite outputs the production site to `dist/`.

## Deploy to Netlify
This project includes `netlify.toml`.
- Build command: `npm run build`
- Publish directory: `dist`

Connect the GitHub repository to Netlify, or upload the generated `dist` folder using Netlify Drop.

## Notes
- Product content and prices are demo data in `src/App.jsx`.
- Cart, wishlist, search, category filtering, language switching, and demo checkout work in the browser.
- Checkout does not process real payments or submit orders to a server.
- Product photos are loaded from Unsplash and therefore require an internet connection.
