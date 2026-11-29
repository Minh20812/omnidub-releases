# 🎙️ Voice TTS Engines Setup Guide / Hướng dẫn cài đặt Giọng đọc TTS

OmniDub supports three TTS architectures depending on your hardware and quality preferences.

---

## 1. Web Speech API (Browser Native — Free & Zero Latency)

Uses built-in high-quality **Natural Voices** directly from Google Chrome or Microsoft Edge.

### A. Google Chrome
1. Open any webpage, right-click on an empty area, and select **Open in reading mode** *(Mở ở chế độ đọc)*.
   * **Shortcuts:** `Alt + Shift + R` (Windows/Linux) or `Cmd + Option + R` (macOS).
2. On the top toolbar of the Reading Mode panel, click the **Voice** icon (speaker/soundwave) ➔ scroll down and select **Languages...**.
3. Toggle **ON** your desired language (e.g., *Vietnamese* or *English*). Chrome will automatically download the **Natural** voice pack in the background.
4. Once downloaded, select a voice labeled **Natural** (e.g., *Google Tiếng Việt 5 (Natural)*) to preview.
5. Reopen the OmniDub extension ➔ **Voice & Playback** ➔ select the downloaded voice.

> **⚠️ Important Tip:** Chrome unloads cached Natural voices after long periods of inactivity. Pin the **Reading Mode** icon to your toolbar and toggle it open/closed once to restore your saved voices.

### B. Microsoft Edge
1. Press `Ctrl + Shift + U` (Windows/Linux) or `Cmd + Shift + U` (macOS) to open **Read Aloud**.
2. Click **Voice Options** on the top toolbar and select a **Natural** voice (e.g., *Microsoft Nam Minh Online (Natural)* or *HoaiMy*).
3. Reopen OmniDub ➔ **Voice & Playback** and select the voice.
   * *If voices fail to load, refer to [Microsoft Immersive Reader Language Packs](https://support.microsoft.com/en-US/education/download-languages-and-voices-for-immersive-reader-read-mode-and-read-aloud).*

---

## 2. MS TTS (Microsoft Edge Cloud TTS)

Expressive cloud voices across dozens of languages without using local CPU/GPU.

1. Open the Telegram Bot: **[@omnidubttsbot](https://t.me/omnidubttsbot)** to obtain your free daily **Proxy Token**.
   * *⚠️ Note: Tokens expire every **24 hours**. Request a new one from the bot when expired.*
2. Open OmniDub popup ➔ **Voice & Playback** ➔ Toggle **MS TTS** ON.
3. Paste your token into **Proxy Token** and click **Check**.
4. Choose your **Language** and **Voice** (e.g., `vi-VN-HoaiMyNeural`, `vi-VN-NamMinhNeural`).

---

## 3. Server TTS (AI Models: VieNeu / OmniVoice / Piper)

Next-generation neural voices with regional Vietnamese accents (*Ngọc Lan, Gia Bảo, Thái Sơn, Phạm Tuyên...*) and lifelike intonation.

1. Launch the AI Server on **Google Colab** (free cloud GPU), a private VPS, or your local PC:
   * **VieNeu Colab Notebook:** [Open in Google Colab](https://colab.research.google.com/drive/1mSqyDikIcTG1ZG9yEor5mPBnnWHcffCq?usp=sharing)
   * **OmniVoice / Piper Colab:** [Get latest notebook on Telegram](https://t.me/c/3640482632/1/4232)
2. Copy the generated public **Server / Tunnel URL** from Colab.
3. Open OmniDub ➔ **Voice & Playback** ➔ Toggle **SERVER TTS (AI)** ON.
4. Paste the link into **Server URL** ➔ Click **Check** ➔ Pick a voice from the dropdown list or enter a custom voice ID.