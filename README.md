# ✨ Zoya — Real-Time Emotionally Aware Voice AI

<div align="center">
  <img src="C:\Users\srija\Downloads\zoya.jpeg" alt="Zoya AI Interface" width="800" />
  <br />
  <p>
    <strong>A low-latency, conversational voice companion featuring live sentiment tracking, contextual memory, and an interactive holographic UI.</strong>
  </p>

  <p>
    <img src="https://shields.io" alt="TypeScript" />
    <img src="https://shields.io" alt="React" />
    <img src="https://shields.io" alt="Vite" />
    <img src="https://shields.io" alt="Bun" />
  </p>
</div>

---

## 🌟 Key Features

* **🎙️ Real-Time Voice Streaming:** Bi-directional, low-latency audio capture and playback (`AudioRecorder`, `AudioStreamer`, and `LiveSession`) for natural, uninterrupted conversations.
* **💜 Live Emotion & Persona Engine:** Dynamically tracks and displays conversational mood (`+ HAPPY`) alongside customizable persona settings (`PersonaModal`, `PersonaBadge`).
* **🧠 Contextual Memory Recall:** Remembers key details across interactions (`Memory` counter) to keep responses personal and relevant.
* **🌌 Reactive Holographic UI:** Features an atmospheric dark-mode background (`AtmosphereBackground`), live audio waveform (`WaveformBar`), and a dynamic visual orb (`OrbVisualizer`).
* **🎉 Dynamic Celebrations & Multi-Language Support:** Built-in support for multiple languages (`languages.ts`), quick prompts (`QuickPrompts`), tool execution toasts (`ToolToast`), and special occasion overlays (`CelebrationOverlay`, `SpecialOccasionsModal`).

---

## 🛠️ Tech Stack & Architecture

* **Frontend:** React, TypeScript, Vite
* **Backend / Runtime:** Bun / Node.js (`server.ts`)
* **Audio Pipeline:** Custom Web Audio API handlers (`AudioRecorder.ts` & `AudioStreamer.ts`) connected to a real-time `LiveSession` client.

---

## 🚀 Getting Started

### Prerequisites
Make sure you have [Bun](https://bun.sh) (or Node.js) installed on your machine.

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com
   cd zoya-voice-core
   ```

2. **Install dependencies**
   ```bash
   bun install
   ```

3. **Configure Environment Variables**
   Copy the example environment file and add your API keys:
   ```bash
   cp .env.example .env
   ```

4. **Start the Development Server**
   ```bash
   bun run dev
   ```

---

## 📂 Project Structure

```text
├── assets/
│   └── zoya.jpeg              # Interface preview screenshot
├── server.ts                  # Backend server & real-time session handling
├── src/
│   ├── components/            # UI components (OrbVisualizer, WaveformBar, PersonaModal, etc.)
│   ├── services/              # Core audio & session logic (AudioRecorder, AudioStreamer, LiveSession)
│   ├── data/                  # Language configurations (languages.ts)
│   ├── App.tsx                # Main application state & layout
│   └── types.ts               # TypeScript interfaces
└── package.json               # Project dependencies and scripts
```

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to open an issue or submit a pull request.

## 📝 License

This project is open-source and available under the [MIT License](LICENSE).

