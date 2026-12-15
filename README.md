# My Money Manager

A personal finance web app (installable PWA) built for educational and personal tracking purposes. Track income, expenses, transfers, loans, investments, and net worth across multiple bank accounts and cash. Works offline with all data stored locally on your device.

## Host on GitHub Pages
1. Create a new **Public** repository on [github.com](https://github.com) (for example, `money-manager`).
2. Upload all files from this folder directly to the repository root:
   - `index.html`
   - `manifest.webmanifest`
   - `sw.js`
   - `apple-touch-icon.png`
   - `icon-192.png`
   - `icon-512.png`
   - `icon-maskable-512.png`
   - `README.md`
3. Open your repository **Settings** → **Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**, pick `main` and `/ (root)`, then click **Save**.
5. Wait about 1 minute and open `https://YOUR-USERNAME.github.io/money-manager/`.

## Install on Your Phone or Computer
- **Android / Desktop Chrome or Edge:** Open the hosted link and tap **Install app** (in the **Accounts** tab) or click the browser's install icon in the address bar.
- **iPhone / iPad (Safari):** Open the hosted link in Safari, tap **Share**, and select **Add to Home Screen**.

## Notes
- Data is saved in your browser's local storage on each device. Use **Accounts → Backup / restore** to download a separate `.json` backup file or restore from a saved backup file on any device.
- Whenever you update the app files on GitHub, change `'money-manager-v5'` in `sw.js` to a new version (e.g., `'money-manager-v5'`) so installed PWAs refresh automatically.
