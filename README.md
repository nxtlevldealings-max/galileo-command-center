# GALILEO — Communications Command Center

**Clarity. Connection. Intelligence.**

A mobile-first Progressive Web App for organizing communications in a local browser workspace. The Aurora Spectrum light theme is the default. Sample records are labelled DEMO in the interface.

## What works locally
- Command Center and rolling communications monitor (All / Phone Apps / Com Apps / Emails), play/pause, next/previous, rotation speed and full-screen.
- Universal Inbox with search, filters, message details, read/unread, notes, local reply drafts and archive.
- Manual phone and messaging records; email draft composer.
- Contact and organization CRUD.
- Priority views and follow-up reminders with completion/reopen.
- Galileo deterministic local commands, reports, activity, notifications, settings, import/export and reset.
- Browser localStorage persistence and an offline application-shell service worker.
- Notification Sound Center with 25 synthesized preview tones, volume control, category assignments, stop controls, and local test alerts.

## Honest limitations
This is a **local/demo release**, not a connected communications provider. No Gmail, Outlook, iCloud, Yahoo, WhatsApp, Telegram, Messenger, TextNow, carrier, iPhone Phone, SMS or iMessage account is authorized. Local actions do not sync externally. A regular PWA cannot inspect private iPhone call/SMS/iMessage databases. Push notifications and background monitoring are not configured. Galileo uses deterministic local commands; no AI backend is connected.

For production integrations, add a secure backend with provider OAuth, server-side token storage, least-privilege scopes, webhook processing and an explicit consent/revocation flow. Never put API secrets or refresh tokens in frontend code.

## Files
- `index.html` — complete single-page application and styles.
- `manifest.json` — PWA manifest.
- `service-worker.js` — versioned static-shell cache. Dynamic communication content is not cached.
- `assets/galileo-avatar.png` — generated Galileo brand portrait crop.
- `icons/` — generated application icon sizes.

## Host using GitHub Pages
1. Create a GitHub repository, for example `galileo-command-center`.
2. Upload the contents of this folder (keep the `icons` and `assets` folders).
3. In repository **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. Wait for GitHub Pages to publish the HTTPS URL. If deploying to a project subpath, the relative paths in this package are already designed for that deployment.
5. Open the published URL in **Safari** on your iPhone.
6. Tap **Share** → **Add to Home Screen**.
7. Keep **Open as Web App** enabled if shown, then tap **Add**.
8. Launch Galileo from the Home Screen. It opens in standalone mode where supported.

## Updates
Upload the changed files to the same repository and commit. Reopen/reload the PWA while online. The service worker uses a versioned shell cache; when changing the shell, increment `CACHE` in `service-worker.js` (for example `galileo-shell-v2`) to force a fresh shell cache.

## Data and backup
Data is stored in this browser's localStorage and is device/browser-specific. Use **Settings → Export JSON** regularly. Importing a backup replaces current local data after confirmation. Clearing site data or uninstalling browser data can remove local records. Do not treat localStorage as encrypted secure storage for sensitive information.

## Verification notes
The package was generated and its HTML/JS syntax, JSON manifest, and static asset paths were checked during build. It has not been deployed to HTTPS or exercised in a real iPhone Safari session in this environment. Browser-specific behavior, service-worker installation and every interactive path should be tested after hosting.
