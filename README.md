<div align="center">

# 🟣 Nir Assistant

**A Bengali-first, voice-driven AI assistant for Android — powered by Google Gemini.**

Talk to your phone in Bangla or English. Nir can call, text, set reminders, track expenses, control apps and even operate your screen for you.

![Platform](https://img.shields.io/badge/platform-Android%208.0%2B-3DDC84?logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-Jetpack%20Compose-7F52FF?logo=kotlin&logoColor=white)
![Version](https://img.shields.io/badge/version-2.3.6-blue)
![License](https://img.shields.io/badge/license-MIT-green)

</div>

---

## ✨ Overview

**Nir Assistant** is a native Android voice assistant built with Kotlin and Jetpack Compose. It uses the **Gemini API** (bring your own key) for chat, tool calling and real-time voice, and is designed first for Bengali speakers — the UI defaults to Bangla and the wake phrase works in both Bangla and English.

> Say **“Hey Nir”** or **“আসসালামু আলাইকুম”** and the assistant pops up, ready to listen.

## 🆕 What's new in v2.3.6

- ✨ Redesigned briefing — colourful cards, new header and 3D icons, compact layout
- Bengali date and Bangabda calendar with a swap button
- Weather condition and rain probability in the briefing
- Important news and a daily inspiration in the briefing
- ✅ Today's plan — add tasks, mark done or important, delete, progress tracking, add from reminders
- 🎂 Birthday reminders — tell Nir by voice or chat; reminded the day before and at 9 AM on the day, every year
- 🎙️ Better Bangla speech recognition and standard Bangla replies
- 🛠️ Fixed alarms not being set

## 🚀 Features

### 🎙️ Voice & conversation
- **Live voice mode** – real-time, low-latency conversation over Gemini's Live (WebSocket) API
- **Classic mode** – speech-to-text → Gemini → text-to-speech
- **Wake word** – hands-free activation with *Hi Nir / Hey Nir / Hello Nir / আসসালামু আলাইকুম / "তুমি কি শুনতে পাচ্ছ"*
- **Streaming chat** with Markdown rendering and saved chat history
- **Persistent memory** – Nir can remember and forget facts about you
- **Personas** – Friendly, Focused, Balanced and Playful personalities
- **Male / female characters** with animated onboarding and voice prompts
- **Voice engines** – built-in phone TTS, Gemini voices, or optional ElevenLabs / Cartesia
- **Automatic fallback** to a backup text engine if the primary model is unavailable

### 🛠️ Built-in tools (function calling)

| Category | What Nir can do |
|---|---|
| 📞 Communication | Make direct calls, send SMS, WhatsApp messages & calls, send email, search contacts, read SMS and call log |
| ⏰ Productivity | Alarms, timers, reminders, calendar events, today's task plan, birthday reminders, morning, noon and night briefings with the day's transaction summary and local weather |
| 💸 Expenses | Add expenses by voice, view summaries, sync |
| 📱 Phone control | Open apps, toggle torch, volume, brightness, Do Not Disturb, connectivity panels, media control |
| 🖥️ Screen control | Read what's on screen, tap/scroll/type via the Accessibility Service, take screenshots |
| 📷 Camera & vision | Take photos, record video, open gallery, describe the screen or camera view |
| 🌐 Web | Web search, open URLs, YouTube playback, weather, Maps |
| 🔔 Notifications | Read and summarise notifications, mute noisy apps |
| 📁 Files | Read downloads, download files, copy to clipboard |
| 🧠 Memory | Save, recall and forget personal facts |

### 🎨 Personalisation
- Multiple themes, light / dark mode, accent colours, corner & spacing styles
- Animated glowing orb, wallpaper-style backgrounds, adjustable text size & motion
- Home-screen **widget**, **Quick Settings tile** and **launcher shortcuts**
- Share text from any app straight to Nir
- In-app **update checker**

## 🧱 Tech stack

| Layer | Technology |
|---|---|
| Language | Kotlin |
| UI | Jetpack Compose, Material 3 |
| Local data | Room (SQLite), SharedPreferences |
| Networking | OkHttp (REST, SSE streaming, WebSocket) |
| AI | Google Gemini API (text + Live audio) |
| Async | Kotlin Coroutines / Flow |
| Security | AES encryption with Android Keystore for API keys |

**Min SDK** 26 (Android 8.0) · **Target SDK** 35

## 🔑 API key

Nir needs your own free **Gemini API key** from [Google AI Studio](https://aistudio.google.com/apikey). You add it inside the app under **Settings**, and it is stored encrypted using the Android Keystore. No key is bundled with the app.

## 🔐 Permissions & privacy

Nir is powerful, so it asks for a lot. Every permission is used only for the matching feature and you can deny any of them.

| Permission | Used for |
|---|---|
| Microphone | Voice commands and wake word |
| Contacts / Phone / SMS / Call log | Calling, messaging, reading history |
| Calendar | Creating and listing events |
| Camera | Photos, video, vision features |
| Location | Weather, maps |
| Notification access | Reading / summarising notifications |
| Accessibility service | Reading and operating the screen on your request |
| Display over other apps | Pop-up assistant |
| Write settings, DND access | Brightness, Do Not Disturb |
| Install packages | In-app updates |

**Privacy notes**
- Your prompts, and audio in Live mode, are sent to Google's Gemini API using *your* key. Review [Google's terms](https://ai.google.dev/gemini-api/terms).
- If the primary model fails, text may be sent to a backup service (pollinations.ai).
- Optional TTS providers (ElevenLabs, Cartesia) only receive text when you enable them.
- Chat history, memories and expenses are stored **locally on your device**; backups are disabled.
- Always-on wake-word listening uses extra battery. You can turn it off in Settings.

## 📄 License

Released under the **MIT License** — see [LICENSE](LICENSE) for details.

> ℹ️ This repository currently contains the project description only. Source code is not published here yet.

## 🙏 Acknowledgements
- [Google Gemini](https://ai.google.dev/) for the AI backbone
- [Jetpack Compose](https://developer.android.com/jetpack/compose), [Room](https://developer.android.com/training/data-storage/room) and [OkHttp](https://square.github.io/okhttp/)

---

<details>
<summary><b>🇧🇩 বাংলায় সংক্ষেপে</b></summary>

**Nir Assistant** হলো Android-এর জন্য একটি বাংলা-ফার্স্ট ভয়েস AI অ্যাসিস্ট্যান্ট। এটি Google Gemini ব্যবহার করে। “Hi Nir”, “Hey Nir”, “Hello Nir”, “আসসালামু আলাইকুম” বা “তুমি কি শুনতে পাচ্ছ” বললেই অ্যাসিস্ট্যান্ট চালু হয়।

**কী কী করতে পারে:** কল ও SMS করা, WhatsApp মেসেজ, অ্যালার্ম/টাইমার/রিমাইন্ডার, ক্যালেন্ডার ইভেন্ট, খরচের হিসাব, অ্যাপ খোলা, স্ক্রিন কন্ট্রোল, ক্যামেরা, ওয়েব সার্চ, আবহাওয়া, নোটিফিকেশন পড়া এবং আপনার তথ্য মনে রাখা।

**API key:** [Google AI Studio](https://aistudio.google.com/apikey) থেকে নিজের Gemini API key নিয়ে অ্যাপের Settings-এ দিতে হয়।

**লাইসেন্স:** MIT

</details>

<div align="center">

Made with ❤️ in Bangladesh by [NH Tech Info BD](https://github.com/nhtechinfobd)

</div>
