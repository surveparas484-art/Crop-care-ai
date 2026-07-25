# 🌿 CropCare AI — Intelligent Crop Disease Detection & Farmer Assistant

CropCare AI is a mobile-first, single-file web app concept built for a national-level hackathon. It gives farmers a fast, camera-based way to check crop health and get plain-language treatment advice, alongside weather, fertilizer, and crop-planning tools — all in one place, with no install and no backend required.

## Project Overview

Farmers, especially in regions with limited access to agronomists, often lose crops to diseases that could have been treated early if identified sooner. CropCare AI puts a disease-detection and advisory assistant directly on a farmer's phone: point the camera at a leaf, get an instant (demo) diagnosis, and receive organic and chemical treatment options in one screen.

The entire front end — markup, styling, and logic — lives in a single `index.html` file so it can be opened directly in any browser or dropped into a static host (Replit, GitHub Pages, Netlify) with zero build steps.

## Features

- **Splash screen** with an animated "Field Scan" loading ring
- **Login** by name + mobile number, or **Continue as Guest** (saved via `localStorage`)
- **Home dashboard** with quick-access cards: Scan Crop, AI Assistant, Weather, Crop History, Nearby Agri Centres, Fertilizer Calculator, Disease Alerts, Crop Recommendation
- **AI Disease Detection** — upload or capture a leaf photo, animated scan effect, mock confidence + severity result
- **Disease Report** — symptoms, cause, treatment, organic solution, chemical solution, prevention tips, recovery advice
- **AI Farmer Assistant** — chatbot that calls the **real, live Google Gemini API** once you add a free API key in Settings; falls back to demo keyword replies otherwise
- **Weather** — mock temperature/humidity/rain cards plus AI-style advice
- **Crop Recommendation** — pick state, soil type, and season to get a suggested crop with reasoning
- **Fertilizer Calculator** — crop + land size in, quantity/cost/timing out
- **Crop History** — every scan is saved locally and listed chronologically
- **Nearby Agriculture Centres** — a **real live map** (Leaflet + OpenStreetMap) centred on your actual GPS location, with nearby agriculture-tagged points pulled live from the free Overpass API; falls back to sample listings if none are found nearby
- **Disease Outbreak Map** — colour-coded hotspot risk cards (red/amber/green)
- **Live Crop Alert Notifications** — real, on-device browser notifications on a timer once enabled (see limitations below)
- **Voice Assistant** — real speech-to-text (Web Speech API) sends your question to the same live/demo AI reply engine, then speaks the answer back aloud with real text-to-speech
- **Multi-language toggle** — English / Hindi / Marathi (demo translation switch)
- **Dark / Light mode** toggle, saved per device
- **About** and **Contact** pages

### What's genuinely "live" vs. demo, and why

This app is still a single static HTML file with **no backend server**, so here's exactly what real integration was possible and what still needs infrastructure:

| Feature | Status | Notes |
|---|---|---|
| AI Assistant / Voice Assistant replies | **Real**, once you add a Gemini API key | Calls Google's Gemini API directly from the browser (Settings → AI API Key). Without a key, it uses demo keyword replies. |
| Voice input & spoken replies | **Real**, no key needed | Uses the browser's built-in Web Speech API (speech-to-text) and SpeechSynthesis (text-to-speech). |
| Nearby Agriculture Centres map | **Real**, no key needed | Uses your device's real GPS (`navigator.geolocation`) and live OpenStreetMap data via the free Overpass API, rendered with Leaflet.js. |
| Crop Alert notifications | **Real on-device notifications**, but only while the app is open | Uses the browser's real Notification API on a timer. True server-pushed real-time alerts (delivered even when the app is closed) need a backend + Service Worker + Firebase Cloud Messaging or Web Push — see the comment above `startLiveAlerts()` in the code for where to plug that in. |
| Disease detection (`runDetection`) | Still demo/mock | Needs a real vision model (Gemini Vision or TensorFlow.js) — see "Where to Plug In Real AI" below. |

### Getting a free Gemini API key

1. Go to [aistudio.google.com/apikey](https://aistudio.google.com/apikey) and sign in with a Google account.
2. Create a free API key.
3. In the app, go to **Settings → AI API Key**, paste it in, and tap **Save Key**.
4. The AI Assistant and Voice Assistant will now show a **Live** badge and give real AI answers.

**Security note:** the key is stored in this browser's `localStorage` and sent directly from the browser to Google — that's fine for a hackathon demo, but for a public production app you should proxy the request through your own backend so the key is never exposed client-side.

## Technology Stack

- HTML5, CSS3 (custom design system, glassmorphism, gradients), vanilla JavaScript
- [Bootstrap 5](https://getbootstrap.com/) (CDN) for grid/utility helpers
- [Font Awesome 6](https://fontawesome.com/) (CDN) for icons
- Google Fonts — Space Grotesk (display), Inter (body), JetBrains Mono (data readouts)
- [Leaflet.js](https://leafletjs.com/) (CDN) + OpenStreetMap tiles for the live map
- **Google Gemini API** (`generativelanguage.googleapis.com`) for real AI chat replies, called directly from the browser
- **OpenStreetMap Overpass API** for live, key-less nearby agriculture point data
- Web Speech API (`SpeechRecognition` + `SpeechSynthesis`) for real voice input and spoken replies
- Browser `Notification` API for real on-device crop alerts
- Browser `localStorage` for login state, crop history, theme, language, API key, and alert preference

No backend, database, or build tooling is required — everything above runs from a static file.

## Folder Structure

```
cropcare-ai/
├── index.html   # Entire app: markup + CSS + JavaScript
└── README.md    # This file
```

## How to Run

1. Download `index.html`.
2. Double-click it (or open it in any modern browser — Chrome recommended for camera + voice features).
3. That's it — no server, no `npm install`, no build step.

To deploy a shareable link (e.g. for a hackathon demo), drop `index.html` into a static HTML template on Replit, Netlify, Vercel, or GitHub Pages.

## Where to Plug In Real AI

The app is built with clearly commented placeholder functions so real AI services can be dropped in without restructuring the UI:

- `runDetection()` — currently returns a random mock result after a simulated delay. Replace with a call to **Gemini Vision** (multimodal) or a client-side **TensorFlow.js** model, passing the captured image (`currentImageData`, a base64 string).
- `getAIReply()` — currently does simple keyword matching for the chatbot. Replace with a call to the **Claude API** or **Gemini API**, sending the farmer's message (and optionally their last scan result) as context.
- `getRecommendation()` and `calcFertilizer()` — currently use simple lookup tables/formulas. Replace with real agronomic datasets or an API for more accurate, region-specific results.

## Future Enhancements

- Real AI vision model integration (Gemini Vision / TensorFlow.js) for accurate disease detection
- Live weather data via a weather API (e.g. OpenWeatherMap)
- Google Maps / Places integration for real nearby agriculture centres
- Live outbreak data plotted on an interactive map (Leaflet/Google Maps)
- Push notifications instead of in-app demo reminders
- Full multi-language coverage (currently a demo toggle covering key labels)
- User accounts with cloud sync (Firebase/Supabase) instead of local-only storage
- Offline-first PWA support with a service worker for low-connectivity farm areas

## Screenshots

*Add screenshots here after your first run — splash screen, dashboard, disease report, and chatbot views work well for a hackathon submission.*

## License

MIT License — free to use, modify, and build upon for educational and hackathon purposes.
