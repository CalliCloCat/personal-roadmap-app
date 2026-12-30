# Full-Spectrum Tech Mastery — PWA Package

A ready-to-install **Progressive Web App (PWA)** wrapping your finalized 175-day learning roadmap (`Code & Cyber Mastery` 91d + `Hardware & Laptop Engineering` 42d + `Web Design & Full-Stack Dev` 42d), including Phase 5 (Week 13: Data Mining & Crypto/Bitcoin Mining), all 27 free Vault resources, and offline caching.

## Included Files

- `index.html` — Exact 175-day app with PWA manifest, Apple touch icon, theme-color, and service worker registration added.
- `manifest.json` — Standalone app manifest using relative `./` paths (works on GitHub Pages subpaths like `username.github.io/repo/` and `localhost:8000`).
- `sw.js` — Versioned service worker (`tech-mastery-pwa-v1`) providing offline caching for the app shell, icons, and CDN libraries.
- `icon.svg`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` — Matching emerald-to-cyan terminal app icons on `#090d16`.

---

## 1. Free Hosting on GitHub Pages

### Option A: Drag-and-Drop (Easiest)
1. Unzip `tech_mastery_pwa.zip`.
2. Create a new public GitHub repository (e.g., `tech-mastery`).
3. Click **Add file → Upload files**, drag **all 8 files** from inside the folder directly into the repo root (so `index.html`, `manifest.json`, and `sw.js` sit at the top level), and click **Commit changes**.
4. Go to **Settings → Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, pick `main` / `/ (root)`, and click **Save**.
5. After ~1 minute, your live HTTPS URL will be `https://<your-username>.github.io/<repo-name>/`.

### Option B: Push from Termux
```bash
mkdir -p ~/tech-mastery && cd ~/tech-mastery
# Copy the extracted files here, then:
git init
git add .
git commit -m "Initial Tech Mastery PWA"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```
Then enable **Settings → Pages** as in Step 4 above.

---

## 2. Run Locally via Termux

```bash
cd ~/tech-mastery
python3 -m http.server 8000
```
Open `http://localhost:8000` in Chrome on your device. (Service workers work automatically on `http://localhost` and `https://`.)

---

## 3. Install as a Fullscreen App

### Android Chrome (Galaxy S26 Ultra & Galaxy Tab A11+)
1. Open your GitHub Pages HTTPS URL (or `http://localhost:8000`) in Chrome.
2. Tap the **⋮** menu → **Add to Home screen** / **Install app**.
3. Confirm **Install** — it will launch fullscreen without browser bars and work offline after first load.

### iOS Safari (Spare iPhone 15)
1. Open your GitHub Pages HTTPS URL in **Safari**.
2. Tap the **Share** button (square with up arrow).
3. Scroll down and tap **Add to Home Screen**.
4. Confirm the name (`Tech Mastery`) and tap **Add**.

---

## 4. Backing Up & Syncing Progress Across Devices

Progress is stored locally per device/browser under the `localStorage` key `full_spectrum_tech_roadmap_v2`. Because each device keeps its own browser storage:
1. Open the **Vault & Log** tab and click **Backup JSON** to save your progress file.
2. Transfer that `.json` file (e.g., via Google Drive) to your other device.
3. On the target device, open **Vault & Log** → **Restore JSON** and pick the file.

*(You can also export **Obsidian (.md)** or **CSV** snapshots anytime from the same tab.)*
