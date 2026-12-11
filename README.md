# ShortsCraft AI Studio (PWA)

A Claude-style, distraction-free conversational studio built for creating **YouTube Shorts (9:16)** in natural Tanglish—complete with custom `/skill` commands, multi-skill `.zip` extraction, deep file inspection, and headless exact-duration `1080×1920` MP4 rendering.

## Files Included (PWA Ready)
- `index.html` — Complete ShortsCraft AI Studio web application
- `manifest.json` — Web App Manifest for Android/Desktop standalone installation
- `sw.js` — Service Worker enabling Chrome **Install app** prompt & offline shell caching
- `icon-192.png` & `icon-512.png` — App icons for home screen & splash screen

## Deploy & Install on Android Chrome
1. Upload all files in this folder to the root of a public GitHub repository.
2. Go to **Settings -> Pages**, set Branch to `main` (`/root`), and click **Save**.
3. Open your live `https://<username>.github.io/<repo>/` URL in **Google Chrome** (make sure **Desktop site** is unchecked).
4. Tap **Install App** in the app header (or Chrome menu -> **Install app**).
5. Open **Model & Unlimited API** in the sidebar (`☰`) and paste your free Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey).
