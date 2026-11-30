# YaadSetu Care

A responsive voice-first personal memory prototype for clinic notes, medicine reminders, expenses, and bill due dates.

## Files

- `index.html` — app structure and metadata
- `styles.css` — responsive visual design
- `app.js` — voice capture, optional on-device AI, recap parsing, confirmation, reminders, and local saving

## Run locally

Open `index.html` in a modern browser. No build step or server is required. Notes are saved in that browser's local storage.

## Voice and wake phrase

Voice input uses the browser's Web Speech API when supported and may require microphone permission. Typing and the sample recap work without voice support. For hands-free mode, tap **Enable wake word**, allow microphone access, then say “YaadSetu” followed by your recap. Wake-word listening works only while the page is open and the screen is awake; it stops when you turn it off or close the page. Browser speech recognition can use an online service unless the browser supports on-device recognition. Typing remains available as a fallback.

## Optional device AI

Tap **Connect device AI** to try the browser's built-in on-device Prompt API. If the browser exposes that API and the device meets its requirements, YaadSetu uses it to organize your recap into editable note drafts. The model session stays in the browser; this prototype does not send recap text to an AI server. Disconnect it any time. If the browser or device does not support the API, recap extraction falls back to the included local parser.

This does not connect generically to Siri, Google Assistant/Gemini, or other operating-system assistants: websites do not have a standard permissioned API to invoke and use those assistants as an embedded model. A future native app can integrate platform-specific assistant capabilities where available and permitted.

## Publish with GitHub Pages

1. Create a GitHub repository and upload all three app files plus this README to its root.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, then select `main` and `/ (root)`.
4. Save. GitHub Pages will provide the site URL after deployment.

## Prototype notes

- Includes fictional sample entries and a clear demo-data label.
- Device AI availability varies by browser, operating system, and device capability. English extraction is the most dependable currently; Hindi and mixed-language understanding can vary.
- AI-extracted entries are drafts; the user must review them before saving.
- It does not diagnose, alter treatment, place medicine orders, or make real payments.
- Auto-pay only saves a demo preference locally.
