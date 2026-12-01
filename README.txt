VideoDrop complete starter project (v1)
=====================================
Files:
- index.html: UI and client-side logic
- manifest.json: installable web-app metadata
- sw.js: simple same-origin cache for offline app shell

Run locally:
1. Extract ZIP.
2. Open index.html in Acode/browser. Most UI functions work in local preview.
3. For PWA install/offline shell, host on HTTPS (e.g. GitHub Pages) because service workers need a secure context.

Features:
- Premium mobile-first dark UI
- Home / Downloads / Settings navigation
- Direct video file URL validation
- Attempt browser CORS fetch-to-blob download; fallback opens URL
- Recent activity stored locally (optional toggle)
- Remove individual records / clear history
- Service-worker caching of app shell for hosted HTTPS version

Limitations:
- It does NOT download/extract videos from YouTube, Instagram or other social-media platforms.
- Browser CORS policies, server headers, network errors, file size and permissions may prevent blob downloads.
- No custom server, database or APK included.
- Only download content you own or have permission to save; use official platform offline features for content subject to platform restrictions.
