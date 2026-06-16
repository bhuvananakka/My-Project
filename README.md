# 🤟 Silent Voice — ASL Translator

A single-file, browser-based American Sign Language (ASL) tool that uses your webcam and AI to help you learn, practice, and communicate using hand signs.

---

## Features

### ✋ Sign → Text (Live Detection)
Uses your webcam and Google MediaPipe to detect hand landmarks in real time and classify ASL alphabet letters. Detected letters are streamed into a live transcript you can copy, speak aloud (text-to-speech), or clear.

### ⌨️ Text → Sign (Sign Animator)
Type any word or sentence and watch each letter animated as its corresponding ASL hand sign, complete with a description of the handshape. Supports adjustable playback speed and voice input via the Web Speech API.

### 📚 Learn
An interactive reference grid of the full ASL alphabet (A–Z). Each card shows the letter, its hand emoji representation, and a description of the handshape. Click any card to mark it as learned and track your progress.

### 🎯 Practice Mode
Randomised letter drills using your webcam. The app picks a target letter, you sign it, and it scores your attempt in real time using hand landmark detection. Includes an **AI Hint** button powered by the Claude API that gives a short, specific tip for the letter you're practising — and reads it aloud.

### 📞 Video Call (Experimental)
A peer-to-peer video call panel powered by PeerJS. Share your Peer ID with another person to connect. ASL signs detected on your local camera are captioned beneath your feed in real time, providing automatic live captions during the call.

### ⚙️ Settings
- **Anthropic API Key** — stored in `localStorage` and used by the AI Hint feature in Practice mode.
- **MediaPipe status** — shows whether hand tracking is active or idle.

---

## Getting Started

1. **Download** `silentVoice.html`.
2. **Open** it in a modern browser (Chrome or Edge recommended for best MediaPipe and camera support).
3. Click **Dive In** on the landing page (or create/log in to an account — authentication is UI-only in the current build and does not persist data server-side).
4. Grant **camera permission** when prompted.
5. Navigate between panels using the left sidebar.

### Optional: AI Hints
To enable AI-powered signing tips in Practice mode:

1. Get an [Anthropic API key](https://console.anthropic.com/).
2. Click the **key icon** in the sidebar to open the API Key modal.
3. Paste your key and click **Save**. It will be stored in your browser's `localStorage`.

---

## Tech Stack

| Component | Technology |
|---|---|
| Hand tracking | [Google MediaPipe Hands](https://google.github.io/mediapipe/solutions/hands) (CDN) |
| AI hints | [Anthropic Claude API](https://www.anthropic.com/) (`claude-sonnet-4-20250514`) |
| Peer video calls | [PeerJS](https://peerjs.com/) (loaded on demand) |
| Voice input | Web Speech API (`SpeechRecognition`) |
| Text-to-speech | Web Speech API (`SpeechSynthesis`) |
| Fonts | Google Fonts — DM Serif Display, DM Mono, Outfit |
| No build step | Pure HTML + CSS + Vanilla JS |

---

## Browser Compatibility

| Browser | Sign Detection | Voice Input | Text-to-Speech | Peer Calls |
|---|---|---|---|---|
| Chrome (desktop) | ✅ | ✅ | ✅ | ✅ |
| Edge (desktop) | ✅ | ✅ | ✅ | ✅ |
| Firefox | ✅ | ⚠️ Limited | ✅ | ✅ |
| Safari | ⚠️ Limited | ❌ | ✅ | ⚠️ |

> Camera access requires a **secure context** (HTTPS or localhost). Opening the file directly via `file://` may block camera access in some browsers — serve it locally with a simple HTTP server if needed.

---

## Project Structure

Everything lives in a single `silentVoice.html` file:

```
silentVoice.html
├── <style>        — All CSS (dark theme, layout, animations)
├── <body>
│   ├── Landing page     — Hero section with auth modal
│   ├── #mainShell       — Sidebar + panel layout
│   │   ├── panel-translate   — Text → Sign animator
│   │   ├── panel-detect      — Sign → Text (webcam)
│   │   ├── panel-learn       — ASL alphabet reference
│   │   ├── panel-practice    — Scored drills + AI hints
│   │   ├── panel-call        — PeerJS video call
│   │   └── panel-settings    — API key + status
│   └── Modals           — Auth, API key
└── <script>       — All JavaScript
    ├── ASL_ALPHA{}       — Hand sign data for A–Z
    ├── MediaPipe init    — Hand landmark detection
    ├── classifyASL()     — Landmark → letter classifier
    ├── Text→Sign queue   — Letter animation loop
    ├── Practice scorer   — Real-time sign grading
    ├── Claude API call   — AI hint fetcher
    ├── PeerJS video call — P2P connection logic
    └── Navigation        — Panel switching, hash routing
```

---

## Limitations & Notes

- **ASL classification is rule-based**, not ML-trained. Accuracy varies by lighting, hand size, and camera angle. A confidence threshold of 65% is required before a letter is committed to the transcript.
- **Authentication is UI-only** — the login/signup modal does not connect to any backend. User data is not persisted beyond the current session (except the API key in `localStorage`).
- **Peer calls are experimental** — the Video Call panel uses a public PeerJS cloud server. For production use, host your own PeerJS server.
- **API key is stored in plain `localStorage`** — do not use this on shared devices.

---

## License

This project is provided as a standalone prototype. See your project's license file for distribution terms.
