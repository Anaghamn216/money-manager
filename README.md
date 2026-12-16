# My Money Manager

A personal finance Progressive Web App (PWA) built for **educational purposes only** (not for commercial use). Track income, expenses, transfers, loans, investments, and net worth across multiple bank accounts and cash. **Works offline** with all data stored locally on your device.

## Features
- Track income, expenses (Needs vs. Wants analysis), transfers, loans, and investments
- Works completely offline via Service Worker caching
- Backup & restore using `.json` file download and upload

## Host on GitHub Pages
1. Create a new **Public** repository on [github.com](https://github.com) (for example, `money-manager`) or open your existing repository.
2. Upload all 8 files from this folder directly to the repository root:
   - `index.html`
   - `manifest.webmanifest`
   - `sw.js`
   - `apple-touch-icon.png`
   - `icon-192.png`
   - `icon-512.png`
   - `icon-maskable-512.png`
   - `README.md`
3. Go to **Settings** → **Pages**, under **Build and deployment** choose **Deploy from a branch**, select `main` and `/ (root)`, and click **Save**.
4. Wait ~1 minute and open `https://YOUR-USERNAME.github.io/money-manager/`.

## Install as an App
- **Android / Desktop Chrome or Edge:** Open the hosted URL and tap **Install app** (under **Accounts**) or use the browser's install button.
- **iPhone / iPad (Safari):** Open the hosted URL in Safari, tap **Share**, and choose **Add to Home Screen**.

## Disclaimer
This project is provided strictly for **educational purposes** and works offline in your browser. **Not for commercial use.**
