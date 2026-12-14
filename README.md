# Saxo Order Ticket: phone app

An app that installs to your phone's home screen (iPhone or Android). It lets you place one exact order: instrument, Buy/Sell, amount, open price (market, limit or breakout stop), stop loss and an optional take profit. It shows your loss if stopped, runs Saxo's precheck, asks you to confirm, then sends the order. It also lists your open orders (with Cancel) and your positions.

It runs entirely in your phone's browser and talks straight to Saxo, with no server in between. Your login is kept only for the current session.

## 1. Put it online (free, about 5 minutes)
Use GitHub Pages:
1. Create a GitHub account, then a new **public** repository named `saxo-ticket`.
2. Upload the 5 files from this `mobile` folder: `index.html`, `manifest.webmanifest`, `icon-192.png`, `icon-512.png`, `README.md`.
3. Go to Settings → Pages → Source: *Deploy from branch* → `main` / root → Save.
4. Your app is now at `https://YOUR-NAME.github.io/saxo-ticket/`.

(Netlify Drop or Cloudflare Pages also work. Any HTTPS address does.)

## 2. Register the app with Saxo
1. Go to https://www.developer.saxo/openapi/appmanagement and choose **Add app**.
2. For the grant type, choose **PKCE**.
3. For the redirect URL, enter exactly your app address from step 1, e.g. `https://YOUR-NAME.github.io/saxo-ticket/`.
4. Copy the **App Key**.

Do this once for SIM (demo money). For LIVE, register a separate live app; Saxo must also enable OpenAPI trading on your live account.

## 3. Install on your phone
1. Open your app address in **Safari** (iPhone) or **Chrome** (Android).
2. Open **Settings** at the bottom of the app, paste the App Key and check the redirect URL, then tap **Save and log in**.
3. Add the app to your home screen: on iPhone tap Share → *Add to Home Screen*; on Android tap ⋮ → *Install app*.

**Quick test without registering:** in Settings, paste a 24-hour demo token from https://www.developer.saxo/openapi/token and tap *Use this token*.

## Notes
- Market orders on FX are sent as Fill-or-Kill; all other entries are Day orders. The stop loss and take profit are Good-till-Cancelled.
- The stop loss is a `StopIfTraded` order. If Saxo's precheck rejects that type for an instrument, tell Claude and it will switch it.
- The app shows a red **LIVE** tag whenever you are on real money.
