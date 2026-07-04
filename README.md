# English OS

Your personal, offline-first, AI-powered English learning system. One folder, no build step, no server required.

## Deploy in 2 minutes (free)
1. Go to https://app.netlify.com/drop (or use GitHub Pages / Cloudflare Pages).
2. Drag this whole folder onto the page.
3. Open the URL it gives you **in Safari on your iPhone** → Share → **Add to Home Screen**.

That's it. It now launches full-screen like a native app, works offline, and stores all data on your device (IndexedDB).

## AI features
- Inside a Claude.ai artifact preview, the AI works out of the box.
- On your own deployment, add your Anthropic API key in **More → Settings → AI** (stored only on your device). Without a key, capture falls back to free dictionary + translation APIs, and everything else keeps working offline.

## Data
- Everything lives on the device. Use **More → Settings → Export backup** regularly; restore on any other device with **Restore backup** (this is also how you move between phone and laptop).
- Data from the earlier prototype (`engos_words_v1` in localStorage) is imported automatically on first launch.

## Honest limits (no server = )
- No real-time multi-device sync (use export/import), no push notifications when the app is closed, no iOS home-screen widgets. Those require a backend and/or a native App Store app.
