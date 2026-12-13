<div align="center">
  <h1>🎙️ OmniDub — AI Subtitle Dubbing & Live Narration</h1>
  <p><strong>Real-time multi-language video dubbing, subtitle optimization, and Live STT across Web, Android Mobile, and TV Box.</strong></p>

  <p>
    <a href="README.vi.md">🇻🇳 Đọc bản Tiếng Việt</a> •
    <a href="https://chromewebstore.google.com/detail/omnidub-ai-subtitle-dubbi/ggemhdpamclclgfenglmbejnohlngilo">🌐 Chrome Web Store</a> •
    <a href="https://t.me/+3e-INRDop3djMWQ9">💬 Telegram Community</a> •
    <a href="https://www.youtube.com/watch?v=GrEy9yMqWEQ">📺 Video Tutorial</a>
  </p>
</div>

---

## 🚀 Overview & Highlights

**OmniDub** (`v2.5.2`) transforms foreign-language videos into natural, real-time dubbed audio. Whether you are watching YouTube, Netflix, Bilibili, iQIYI, Udemy, Coursera, Scrimba, browsing any generic video site, or streaming on Android TV, OmniDub delivers seamless subtitle capture, translation, and AI voice narration.

* **Multi-Platform Ecosystem:** Available for Desktop Browsers (Chrome/Edge/Brave), Mobile Browsers, Scrimba, Android Smartphones, and Android TV Boxes.
* **Hybrid Real-Time Translation (Tele Build):**
  * Uses **Gemini** (default), **Bing LLM**, or **ChatGPT** in a rolling background window paired with an instant **Google GTX** primer so playback starts immediately with multi-tier fallback protection.
  * Store/Mobile builds use **Google GTX** cleanly alongside an **AI Prompt Studio** (`subtitle_translator.html`) for manual AI prompt workflows.
* **Smart Subtitle Cleanup & Optimization:** Auto-detects VTT/SRT/timedtext/encrypted tracks, filters brackets/music/speaker labels and podcast fillers (`uh`, `um`, `you know`...), merges broken captions into complete sentences, and enables **Auto Translate** by default.
* **Live STT Mode (No Subtitles Required):** Real-time speech-to-text dubbing for *any* video website—even streams without subtitles—powered by **Whisper + Silero VAD** over Cloudflare Tunnel and batch TTS prefetching.
* **Flexible TTS Engines:** Zero-setup **Browser Natural Voices**, cloud-based **Microsoft Edge TTS**, offline **ONNX TTS**, or lifelike AI voices (**VieNeu v3 Turbo** with `/tts-batch` & full SRT-to-Audio export).
* **Smart Playback Sync & Ducking:** Automatically lowers background video volume while narration plays and smoothly pauses/resumes if a seek target is still buffering.

---

## 📦 Downloads & Ecosystem Releases

> **Note:** Check the [**Releases**](../../releases) tab for direct `.zip` and `.apk` archives.

### 1. Browser Extensions
| Edition | Platform / Target | Download / Link |
| :--- | :--- | :--- |
| **OmniDub (Official Store)** | Chrome, Edge, Brave (Desktop) | [Chrome Web Store](https://chromewebstore.google.com/detail/omnidub-ai-subtitle-dubbi/ggemhdpamclclgfenglmbejnohlngilo) |
| **OmniDub Latest (Dev/Beta — Tele)** | Desktop & Laptop (Gemini/Bing/ChatGPT + Live STT) | [Telegram Release](https://t.me/c/3640482632/1/4953) / [GitHub Releases](../../releases) |
| **OmniDub for Scrimba** | Optimized for Scrimba interactive courses | [Telegram Release](https://t.me/c/3640482632/1/32) |
| **OmniDub Mobile** | Mobile Browsers (Kiwi, Mises, Edge Mobile) | [Telegram Release](https://t.me/c/3640482632/1/839?single) |
| **Audio Recorder (Add-on)** | Custom-built audio capture utility | [Telegram Release](https://t.me/c/3640482632/1/233) |

### 2. Android Mobile & TV Box App
* **Android Mobile APK:** [Download via MediaFire](https://www.mediafire.com/file/x82y1su1abgosjn/omnidub.apk/file) (or check [GitHub Releases](../../releases))
* **Android TV Box (Downloader by AFTVnews):** Enter code **`9349743`**
* **Phone Remote Control:** Connect your phone and TV Box to the same Wi-Fi network ➔ Open **Settings** on TV ➔ **Login to TV** to cast/control playback. *(DM admin on Telegram for a test access code).*

---

## ⚡ Quick Start Guide

### Subtitle Dubbing (YouTube & Supported Video Sites)
1. Open any video and click the **OmniDub Floating Button** (bottom-right corner) or enable **Auto-Optimize** in the extension popup.
2. *(Optional)* Click **Optimize** to adjust target language, toggle **Auto Translate**, or expand **Cleanup & Merging**.
3. Click **Apply Now** — playback starts immediately while rolling background translation buffers ahead.
4. *(Tele Edition)* Switch translation engine anytime under **Settings → Translation Engine** (`Gemini (Default)`, `Bing LLM`, or `ChatGPT`).

### Live STT Mode (Dub Any Video Website Without Subtitles — Tele Build)
1. Open the extension popup and switch to the **LIVE** tab.
2. Select your **Target Language**.
3. Launch the **Google Colab Server** (Whisper STT + VieNeu TTS) to generate a Cloudflare Tunnel URL.
4. Paste the tunnel link back into OmniDub ➔ Click **Check** ➔ Choose a **Voice** ➔ Click **START**.

---

## 🛠️ Build & Developer Setup

Built with **Vite** and **CRXJS**, producing three isolated MV3 distribution channels from a single codebase:

```bash
npm install

# Build specific channels
npm run build:store    # -> dist/        (Chrome Web Store: GTX + Browser/Edge/ONNX TTS)
npm run build:tele     # -> dist-tele/   (Full Tele: Gemini/Bing/ChatGPT + Live STT + Server TTS)
npm run build:mobile   # -> dist-mobile/ (Mobile browser Shadow-DOM panel)

# Build all channels & run verification suite (113 unit + isolation checks)
npm run test:all
```

### Load Unpacked in Chrome / Edge
1. Open `chrome://extensions/` (or `edge://extensions/`).
2. Enable **Developer mode** (top-right).
3. Click **Load unpacked** and select `dist-tele/` (for the full Tele edition) or `dist/` (for the Store edition).

---

## ☕ Support & Donation

OmniDub is **100% free**. If you find it useful and want to support server costs and ongoing development:

* **International (Ko-fi / PayPal):** [ko-fi.com/minh2128](https://ko-fi.com/minh2128)
* **Vietnam (Momo / Banking):** [me.momo.vn/28C9i7UATqFXfau7](https://me.momo.vn/28C9i7UATqFXfau7)

---

## 🤝 Community & Contact

* **Telegram Group (Support & Updates):** [Join OmniDub Community](https://t.me/+3e-INRDop3djMWQ9)
* **MS TTS Daily Token Bot:** [@omnidubttsbot](https://t.me/omnidubttsbot)
* **Business & Collaboration:** `ngquangminh2128@gmail.com`

---
<p align="center">OmniDub © 2026. Made with ❤️ for borderless learning and entertainment.</p>
