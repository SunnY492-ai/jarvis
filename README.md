# J.A.R.V.I.S. Personal Command Center — upgraded prototype

This upgrade preserves the original Stark-style HUD, glowing core, browser voice input/output, tasks, notes, clock/date, PWA manifest, and service worker. It adds a real OpenAI Responses API backend, multilingual voice selection, an AI conversation panel, local persistent chat history, saved memory context, and web search through the model's built-in web-search tool.

## What works now
- Existing futuristic interface and local task commands.
- Browser speech recognition with English (India), Telugu, and Hindi language selection (browser/device support varies).
- Spoken replies using the device's installed speech voices; voices and pronunciation quality vary by OS/language.
- AI conversation through the secure server-side `/api/chat` route.
- Current-information lookup through the Responses API web search tool.
- Long-term notes and conversation history stored in this browser's local storage.
- PWA install shell over HTTPS.

## Important boundaries
- **The AI brain requires an OpenAI API key and a running backend.** A ChatGPT subscription does not include API credits; API billing is separate.
- Never put the API key in `index.html`, GitHub Pages, or any public repository. Set it as a secret environment variable on the backend host.
- GitHub Pages can host only the static frontend; it cannot run `server.mjs`. Deploy the whole folder to a Node host (for example Render, Railway, or a VPS), or host the frontend separately and configure a same-origin/reverse-proxied backend.
- This version's memory is persistent on the current browser/device only. It does not yet sync between the iPhone and Windows laptop. Cross-device memory requires sign-in plus a secure database.
- iPhone browser speech recognition and background wake-word listening are limited by iOS. The app is tap-to-talk; it cannot continuously listen in the background as a native always-on assistant.
- JARVIS cannot arbitrarily control iOS or Windows from a web page. Device automation requires a separately installed, permissioned companion/Shortcuts workflow. Sensitive actions should always require confirmation.
- Browser speech synthesis is used for voice output in this build. A dedicated realtime speech-to-speech service can be integrated in a later phase; available voice quality and supported languages depend on the selected service.

## Run locally on Windows
1. Install Node.js 20 or newer.
2. Extract this project folder.
3. Open PowerShell in the folder.
4. Set your API key for the current PowerShell window:
   `$env:OPENAI_API_KEY="your_api_key_here"`
5. Optional model override:
   `$env:OPENAI_MODEL="gpt-6.2-sol"`
6. Start JARVIS:
   `node server.mjs`
7. Open `http://localhost:3000` in Chrome or Edge. Microphone access is available on localhost.

## Deploy to a Node hosting provider
- Upload this folder to a private GitHub repository or deploy it directly to a Node host.
- Set the build command to none and start command to `node server.mjs` (or use the included `package.json`).
- Add `OPENAI_API_KEY` as a secret/environment variable in the hosting dashboard. Optionally set `OPENAI_MODEL`.
- Open the HTTPS deployment URL on the iPhone and Windows laptop.
- iPhone: Safari → Share → Add to Home Screen.
- Windows: Chrome/Edge menu → Install app.

## Existing GitHub Pages deployment
If the original project is currently published on GitHub Pages, that site will not gain AI intelligence just by uploading this folder. Move the project to a Node-capable host, or keep GitHub Pages as the frontend and deploy the backend separately with a configured API base URL and CORS/origin restrictions. Do not expose the API key in the frontend.

## API design
- `GET /api/health` reports whether the server has an API key configured (never returns the key).
- `POST /api/chat` accepts recent conversation messages and saved memory, then calls `POST https://api.openai.com/v1/responses` server-side using `gpt-6.2-sol` by default and the built-in web search tool.
- The API key stays on the server.

## Next production steps
1. Add authentication and per-user rate limits before public deployment.
2. Add a database for encrypted, cross-device memory and chat sync.
3. Add a native iOS Shortcut/companion and Windows companion for approved device actions.
4. Add realtime speech-to-speech, with clear AI-voice disclosure and language testing.
5. Add audited tool permissions and confirmation dialogs for consequential actions.
