# BulaBus website

Static landing page and app-store handoff page for [bulabus.org.fj](https://bulabus.org.fj), published with GitHub Pages.

## Publish with GitHub Pages

1. Create a GitHub repository named `bulabus-website` and push this repository to its `main` branch.
2. In **Settings → Pages**, set **Source** to **GitHub Actions**.
3. In **Settings → Pages → Custom domain**, enter `bulabus.org.fj` and save. The `public/CNAME` file is included as a record of the intended domain; the custom domain must also be set in the repository settings for an Actions deployment.
4. At your DNS provider, point the apex domain `bulabus.org.fj` to GitHub Pages using the A/AAAA records listed in [GitHub's custom-domain documentation](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site). Add a `www` CNAME to `<your-github-username>.github.io` only if you want that hostname too.
5. Push to `main`; the workflow deploys the files in `public/`.

## App-store URLs

Edit the `STORE_URLS` object in `public/app/index.html` when the store listings are available. The page detects iOS and Android phones and redirects only after its platform URL has been replaced with a real listing. Until then, it shows a clear “coming soon” message. Desktop visitors see both store options.

## Telegram

The home page and `/app/` link to the BulaBus Telegram bot at [t.me/BulaBusBot](https://t.me/BulaBusBot), which works today while the store listings are pending. If the bot's username changes, update the `https://t.me/BulaBusBot` links in `public/index.html` and `public/app/index.html`.

## Live bus map

`public/map/index.html` is the live bus map at [bulabus.org.fj/map/](https://bulabus.org.fj/map/), linked from the home page and `/app/`. The Telegram bot opens the same page as a Mini App. It loads Telegram's `telegram-web-app.js` only when Telegram launched it (launch data in the URL fragment), so ordinary visitors make no request to telegram.org; inside Telegram it follows Telegram's theme and swaps the website links for a hint about the bot's ride button. When no buses are predicted, it shows an invitation instead of the privacy note: links to the app and the bot and an “Invite a friend” button (the share sheet or a copied link in a browser, Telegram's share dialog inside Telegram). `public/telegram/` only redirects to `/map/`, keeping the fragment, for Telegram clients that still have the old URL.

- It shows only predicted buses from the `get_current_bus_predictions` database function, refreshed every 15 seconds; nobody's individual location is shown. The rider's own position (📍 button) is drawn on the page only and never sent.
- It calls Supabase with the project's publishable key, which is safe to ship to browsers.
- MapLibre GL is vendored in `public/vendor/maplibre-gl-6.22.0/` (BSD-3-Clause, see its `LICENSE.txt`); map tiles come from OpenFreeMap. To upgrade MapLibre, copy `maplibre-gl.mjs`, `maplibre-gl-worker.mjs`, `maplibre-gl.css` and `LICENSE.txt` from the `maplibre-gl` npm package's `dist/` folder into a new versioned folder and update the paths in the page.

## Local preview

Serve `public/` with any static file server, for example:

```sh
python3 -m http.server 8080 --directory public
```

Then open `http://localhost:8080`, `http://localhost:8080/app/` or `http://localhost:8080/map/`.

## Beta signup

`/beta/` collects beta testers. The form posts to the Supabase Edge Function
`beta-signup` (repository `bulabus-email`), which stores the signup in the
private table `beta_signups` and sends a double opt-in email through Resend.
The email links open `/beta/confirm/` and `/beta/unsubscribe/`, which post the
token back to the same function. No secret is involved on the website. The
page is linked from `/app/` and the homepage's join section.
