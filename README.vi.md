<div align="center">
  <h1>🎙️ OmniDub — Thuyết Minh Phụ Đề AI & Live STT</h1>
  <p><strong>Tiện ích thuyết minh video đa ngôn ngữ theo thời gian thực, tối ưu phụ đề thông minh và nhận diện giọng nói Live STT cho Web, Điện thoại Android và TV Box.</strong></p>

  <p>
    <a href="README.md">🇺🇸 English Version</a> •
    <a href="https://chromewebstore.google.com/detail/omnidub-ai-subtitle-dubbi/ggemhdpamclclgfenglmbejnohlngilo">🌐 Chrome Web Store</a> •
    <a href="https://t.me/+3e-INRDop3djMWQ9">💬 Nhóm Telegram</a> •
    <a href="https://www.youtube.com/watch?v=GrEy9yMqWEQ">📺 Video Hướng Dẫn</a>
  </p>
</div>

---

## 🚀 Tổng Quan & Tính Năng Nổi Bật

**OmniDub** (`v2.5.2`) biến mọi video ngoại ngữ thành bản thuyết minh tiếng Việt (hoặc ngôn ngữ bạn chọn) tự nhiên theo thời gian thực. Dù bạn đang xem YouTube, Netflix, Bilibili, iQIYI, học khóa học trên Udemy/Coursera/Scrimba hay xem phim trên Android TV, OmniDub đều tự động bắt phụ đề, dịch mượt và đọc lồng tiếng đồng bộ.

* **Hệ sinh thái đa nền tảng:** Hỗ trợ trình duyệt máy tính (Chrome/Edge/Brave), trình duyệt điện thoại, Scrimba, ứng dụng Android Mobile và Android TV Box.
* **Mô hình dịch lai siêu mượt (Bản Tele):**
  * Dùng **Gemini** (mặc định), **Bing LLM**, hoặc **ChatGPT** chạy cuốn chiếu trong nền kết hợp **Google GTX mồi nhanh** vài câu đầu — bấm phát là nghe ngay, kèm cơ chế tự cứu hộ/fallback đa tầng chống đứt mạch.
  * Bản Store/Mobile dùng **Google GTX** gọn nhẹ kèm trang **AI Prompt Studio** (`subtitle_translator.html`) cho nhu cầu copy prompt sang AI bên ngoài.
* **Làm sạch & ghép câu thông minh:** Tự động bắt phụ đề VTT/SRT/timedtext/mã hóa, xóa ngoặc hiệu ứng `[]`, ký hiệu nhạc `♪`, nhãn người nói, lọc từ đệm podcast (`uh`, `um`, `you know`...), ghép các mảnh phụ đề rời thành câu hoàn chỉnh và **bật sẵn Auto Translate**.
* **Chế độ Live STT (Không cần phụ đề có sẵn):** Nghe và thuyết minh trực tiếp *mọi* website video (kể cả livestream hoặc video không có softsub) nhờ **Whisper + Silero VAD** qua Cloudflare Tunnel và gom lô `/tts-batch`.
* **Đa dạng giọng đọc TTS:** Từ **Giọng tự nhiên của trình duyệt**, **Microsoft Edge TTS**, **ONNX offline**, tới giọng AI tự nhiên qua **Server VieNeu v3 Turbo** (hỗ trợ gom lô `/tts-batch` & xuất full audio từ file SRT).
* **Đồng bộ phát & tự giảm âm gốc:** Tự động hạ nhỏ tiếng gốc của video khi thuyết minh đọc, đồng thời giữ đồng bộ khi tua nhanh.

---

## 📦 Tải Xuống & Các Phiên Bản

> **Lưu ý:** Có thể xem trực tiếp các bản đóng gói `.zip` và `.apk` tại mục [**Releases**](../../releases).

### 1. Tiện ích trình duyệt (Extension)
| Phiên bản | Nền tảng hỗ trợ | Link tải |
| :--- | :--- | :--- |
| **OmniDub (Bản Store chính thức)** | Chrome, Edge, Brave (Máy tính) | [Chrome Web Store](https://chromewebstore.google.com/detail/omnidub-ai-subtitle-dubbi/ggemhdpamclclgfenglmbejnohlngilo) |
| **OmniDub Latest (Dev/Beta — Tele)** | Máy tính & Laptop (Gemini/Bing/ChatGPT + Live STT) | [Telegram Release](https://t.me/c/3640482632/1/4953) / [GitHub Releases](../../releases) |
| **OmniDub cho Scrimba** | Tối ưu riêng cho khóa học tương tác Scrimba | [Telegram Release](https://t.me/c/3640482632/1/32) |
| **OmniDub Mobile** | Trình duyệt điện thoại (Kiwi, Mises, Edge Mobile) | [Telegram Release](https://t.me/c/3640482632/1/839?single) |
| **Audio Recorder (Add-on)** | Tiện ích hỗ trợ ghi/thu âm thanh | [Telegram Release](https://t.me/c/3640482632/1/233) |

### 2. Ứng dụng Android Mobile & TV Box
* **File APK Android Mobile:** [Tải qua MediaFire](https://www.mediafire.com/file/x82y1su1abgosjn/omnidub.apk/file) (hoặc mục [GitHub Releases](../../releases))
* **Android TV Box (ứng dụng Downloader by AFTVnews):** Nhập mã **`9349743`**
* **Điều khiển từ điện thoại:** Kết nối điện thoại và TV Box cùng mạng Wi-Fi ➔ Vào **Settings** trên TV ➔ **Login to TV** để điều khiển phát từ xa. *(Nhắn admin trên Telegram để lấy mã test).*

---

## ⚡ Hướng Dẫn Nhanh

### Thuyết minh video có phụ đề (YouTube & các web hỗ trợ)
1. Mở video bất kỳ và bấm **Nút nổi OmniDub** (góc dưới phải màn hình) hoặc bật **Auto-Optimize** ngay trong popup của extension.
2. *(Tùy chọn)* Bấm **Optimize** để đổi ngôn ngữ đích, bật/tắt **Auto Translate**, hoặc mở rộng mục **Cleanup & Merging**.
3. Bấm **Apply Now** để bắt đầu thuyết minh ngay lập tức trong lúc phụ đề được dịch cuốn chiếu ở nền.
4. *(Bản Tele)* Có thể đổi engine dịch bất kỳ lúc nào tại **Settings → Translation Engine** (`Gemini (Mặc định)`, `Bing LLM`, hoặc `ChatGPT`).

### Chế độ Live STT (Thuyết minh video không có phụ đề — Bản Tele)
1. Mở popup extension và chuyển sang tab **LIVE**.
2. Chọn **Ngôn ngữ đích** muốn nghe.
3. Chạy **Google Colab Server** (Whisper STT + VieNeu TTS) để lấy đường dẫn Cloudflare Tunnel.
4. Dán link vừa tạo vào OmniDub ➔ Bấm **Check** ➔ Chọn **Giọng đọc** ➔ Bấm **START**.

---

## 🛠️ Build & Cài Đặt Từ Mã Nguồn (Dành cho Dev)

Dự án dùng **Vite** + **CRXJS**, build tách biệt 3 kênh phân phối MV3 từ cùng một codebase:

```bash
npm install

# Build từng phiên bản riêng biệt
npm run build:store    # -> dist/        (Bản Chrome Web Store: Google GTX + Browser/Edge/ONNX TTS)
npm run build:tele     # -> dist-tele/   (Bản Tele đầy đủ: Gemini/Bing/ChatGPT + Live STT + Server TTS)
npm run build:mobile   # -> dist-mobile/ (Bản trình duyệt di động)

# Build cả 3 bản & chạy toàn bộ 113 bài kiểm tra tự động + kiểm tra cô lập Store
npm run test:all
```

### Nạp thủ công vào Chrome / Edge
1. Mở `chrome://extensions/` (hoặc `edge://extensions/`).
2. Bật **Chế độ dành cho nhà phát triển (Developer mode)** ở góc trên bên phải.
3. Bấm **Tải tiện ích đã giải nén (Load unpacked)** và chọn thư mục `dist-tele/` (bản đầy đủ) hoặc `dist/` (bản Store).

---

## ☕ Ủng Hộ & Donate

OmniDub hoàn toàn **miễn phí 100%**. Nếu thấy tiện ích hữu ích và muốn tiếp sức chi phí server & phát triển tiếp:

* **Quốc tế (Ko-fi / PayPal):** [ko-fi.com/minh2128](https://ko-fi.com/minh2128)
* **Việt Nam (Momo / Ngân hàng):** [me.momo.vn/28C9i7UATqFXfau7](https://me.momo.vn/28C9i7UATqFXfau7)

---

## 🤝 Cộng Đồng & Liên Hệ

* **Nhóm Telegram (Hỗ trợ & Cập nhật bản mới):** [Tham gia cộng đồng OmniDub](https://t.me/+3e-INRDop3djMWQ9)
* **Bot lấy Token MS TTS mỗi ngày:** [@omnidubttsbot](https://t.me/omnidubttsbot)
* **Hợp tác & Liên hệ:** `ngquangminh2128@gmail.com`

---
<p align="center">OmniDub © 2026. Made with ❤️ cho việc học tập và giải trí không rào cản ngôn ngữ.</p>
