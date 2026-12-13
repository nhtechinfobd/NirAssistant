<div align="center">

# 🟣 Nir Assistant

**A Bengali-first, voice-driven AI assistant for Android — powered by Google Gemini.**

Talk to your phone in Bangla or English. Nir can call, text, set reminders, track expenses, control apps and even operate your screen for you.

![Platform](https://img.shields.io/badge/platform-Android%208.0%2B-3DDC84?logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-Jetpack%20Compose-7F52FF?logo=kotlin&logoColor=white)
![Version](https://img.shields.io/badge/version-2.1-blue)
![License](https://img.shields.io/badge/license-MIT-green)

</div>

---

## ✨ Overview

**Nir Assistant** is an open-source, native Android voice assistant built with Kotlin and Jetpack Compose. It uses the **Gemini API** (bring your own key) for chat, tool calling and real-time voice, and is designed first for Bengali speakers — the UI defaults to Bangla and the wake phrase works in both Bangla and English.

> Say **“হেই নির”** or **“Hey Nir”** and the assistant pops up, ready to listen.

## 🚀 Features

### 🎙️ Voice & conversation
- **Live voice mode** – real-time, low-latency conversation over Gemini's Live (WebSocket) API
- **Classic mode** – speech-to-text → Gemini → text-to-speech
- **Wake word** – hands-free activation with *হেই নির / ওকে নির / হ্যালো নির / Hey Nir / OK Nir*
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
| ⏰ Productivity | Alarms, timers, reminders, calendar events, morning briefing |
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
- In-app **update checker** (GitHub Releases)

## 🧱 Tech stack

| Layer | Technology |
|---|---|
| Language | Kotlin 100% |
| UI | Jetpack Compose, Material 3 |
| Local data | Room (SQLite), SharedPreferences |
| Networking | OkHttp 4 (REST, SSE streaming, WebSocket) |
| AI | Google Gemini API (text + Live audio) |
| Async | Kotlin Coroutines / Flow |
| Security | AES encryption with Android Keystore for API keys |
| Build | Gradle (Kotlin DSL), KSP |

**Min SDK** 26 (Android 8.0) · **Target / Compile SDK** 35 · **Java** 17

## 📂 Project structure

```
app/src/main/java/com/nhtechinfo/nirassistant/
├── ai/          # GeminiEngine, AIController, tool dispatcher, backup engine
├── voice/       # Live client, speech input/output, audio recorder & player
├── tools/       # Tools Nir can call (device, phone, web, expenses, memory…)
├── service/     # Wake-word, accessibility, notification listener, reminders, widget
├── data/        # Room database, DAOs, preferences, repository
├── ui/          # Compose screens, components, theme, view-model
├── domain/      # Models
├── di/          # Dependency wiring
└── util/        # Helpers, update checker
```

## ⚙️ Getting started

### Prerequisites
- Android Studio (latest stable) with Android SDK 35
- JDK 17
- A free **Gemini API key** from [Google AI Studio](https://aistudio.google.com/apikey)

### Build & run

```bash
git clone https://github.com/nhtechinfobd/NirAssistant.git
cd NirAssistant
./gradlew assembleDebug
```

Or open the folder in Android Studio and press **Run ▶**.

Install the APK from `app/build/outputs/apk/debug/`.

### First launch
1. Complete the short onboarding (choose character, persona, enrol your voice).
2. Open **Settings → Gemini API key** and paste your key.
3. Grant the permissions you want Nir to use (microphone, contacts, etc.).
4. Tap the orb and start talking.

> 💡 **No API key is bundled in this repo.** Each user adds their own key in Settings; it is stored encrypted using the Android Keystore.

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

## 🗺️ Roadmap
- [ ] Offline wake-word engine
- [ ] More languages
- [ ] Plugin system for custom tools
- [ ] Wear OS companion

## 🤝 Contributing

Contributions are welcome!

1. Fork the repo
2. Create a branch: `git checkout -b feature/my-feature`
3. Commit: `git commit -m "Add my feature"`
4. Push: `git push origin feature/my-feature`
5. Open a Pull Request

Adding a new tool is easy: create a class implementing `Tool` in `tools/` and register it in `ToolRegistry.kt`.

## 📄 License

Released under the **MIT License** — see [LICENSE](LICENSE) for details.

## 🙏 Acknowledgements
- [Google Gemini](https://ai.google.dev/) for the AI backbone
- [Jetpack Compose](https://developer.android.com/jetpack/compose), [Room](https://developer.android.com/training/data-storage/room) and [OkHttp](https://square.github.io/okhttp/)

---

<details>
<summary><b>🇧🇩 বাংলায় সংক্ষেপে</b></summary>

**Nir Assistant** হলো Android-এর জন্য একটি ওপেন-সোর্স, বাংলা-ফার্স্ট ভয়েস AI অ্যাসিস্ট্যান্ট। এটি Google Gemini ব্যবহার করে। “হেই নির” বললেই অ্যাসিস্ট্যান্ট চালু হয়।

**কী কী করতে পারে:** কল ও SMS করা, WhatsApp মেসেজ, অ্যালার্ম/টাইমার/রিমাইন্ডার, ক্যালেন্ডার ইভেন্ট, খরচের হিসাব, অ্যাপ খোলা, স্ক্রিন কন্ট্রোল, ক্যামেরা, ওয়েব সার্চ, আবহাওয়া, নোটিফিকেশন পড়া এবং আপনার তথ্য মনে রাখা।

**ব্যবহার করার নিয়ম:**
1. প্রজেক্ট ক্লোন করে Android Studio-তে খুলুন।
2. [Google AI Studio](https://aistudio.google.com/apikey) থেকে Gemini API key নিন।
3. অ্যাপের Settings-এ key দিন।
4. অর্ব (orb) ট্যাপ করে কথা বলুন।

**লাইসেন্স:** MIT — ফ্রি ব্যবহার, পরিবর্তন ও বিতরণ করা যাবে।

</details>

<div align="center">

Made with ❤️ in Bangladesh by [NH Tech Info BD](https://github.com/nhtechinfobd)

</div>
