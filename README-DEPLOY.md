# YouTube Shorts Blocker — Landing Page

A responsive, dark single-page product website for the YouTube Shorts Blocker Chrome extension.

## Files
- `index.html` — landing page
- `styles.css` — responsive styling
- `script.js` — mobile navigation and footer year
- `privacy.html` — privacy policy page
- `assets/icon128.png` — extension icon

## Before publishing
1. In `index.html`, replace both `https://chromewebstore.google.com/` button destinations with the exact public URL of your Chrome Web Store listing after it is published.
2. Replace `mailto:REPLACE-WITH-YOUR-SUPPORT-EMAIL` with a real support email, or remove the Contact link if you do not want to publish an email address. The privacy policy directs users to the support contact on the store listing.
3. Re-check `privacy.html` whenever the extension's permissions or data practices change. The current text reflects the included v1.0 source code, which stores the blocking preference and timer end time in `chrome.storage.local` and contains no analytics or remote data transmission code.
4. Test both pages on desktop and mobile before submitting the website URL to the Chrome Web Store.

## Preview locally
Open `index.html` in a browser. For deployment, upload the contents of this folder to a static host.

## Hosting recommendation
Cloudflare Pages is a good fit for this static site. You can also use GitHub Pages or Netlify. No backend or database is required.
