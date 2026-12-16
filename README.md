l<p align="center">
  <img src="assets/backgroundremoved.png" alt="OpenDroid Logo" width="200px">
</p>

<h1 align="center">OpenDroid</h1>

<p align="center">
  <strong>🤖 The Open-Source Autonomous AI Agent for Android</strong>
</p>

<p align="center">
  <em>Your phone. Your rules. Your AI.</em>
</p>

<p align="center">
  <a href="https://github.com/JMAN730/opendroid/releases"><img src="https://img.shields.io/github/v/release/JMAN730/opendroid?style=for-the-badge&color=00FF88&labelColor=0D1117&logo=android&logoColor=white" alt="Release"></a>
  <a href="https://github.com/JMAN730/opendroid/stargazers"><img src="https://img.shields.io/github/stars/JMAN730/opendroid?style=for-the-badge&color=FFD700&labelColor=0D1117&logo=github&logoColor=white" alt="Stars"></a>
  <a href="https://github.com/JMAN730/opendroid/blob/main/LICENSE"><img src="https://img.shields.io/github/license/JMAN730/opendroid?style=for-the-badge&color=00BFFF&labelColor=0D1117" alt="License"></a>
  <a href="https://discord.gg/knRMyFmvpp"><img src="https://img.shields.io/badge/Discord-Join%20Us-5865F2?style=for-the-badge&logo=discord&logoColor=white&labelColor=0D1117" alt="Discord"></a>
</p>

<p align="center">
  <a href="https://www.producthunt.com/products/opendroid?embed=true&amp;utm_source=badge-featured&amp;utm_medium=badge&amp;utm_campaign=badge-opendroid" target="_blank" rel="noopener noreferrer"><img alt="Opendroid  - Autonomous A.I agent for Android. | Product Hunt" width="250" height="54" src="https://api.producthunt.com/widgets/embed-image/v1/featured.svg?post_id=1205420&amp;theme=light&amp;t=1784972318707"></a>
</p>

<p align="center">
  <a href="#-features">Features</a> •
  <a href="#-architecture">Architecture</a> •
  <a href="#%EF%B8%8F-getting-started">Get Started</a> •
  <a href="#-supported-llm-providers">Providers</a> •
  <a href="#-license">License</a>
</p>

---

## 🎯 What is OpenDroid?

OpenDroid isn't just another chatbot. It's a **fully autonomous AI agent** that lives on your Android phone and actually *does things* for you.

> *"Check if it's going to rain tomorrow, and if so, text my wife that I'll be late and set an alarm for 6 PM."*

OpenDroid will **plan** this as 3 steps, **execute** each one, **verify** the results, and **adapt** if anything fails — all without you lifting a finger.

---

## ✨ Features

### 🧠 Autonomous Agent Engine
| Capability | Description |
|------------|-------------|
| **Self-Planning** | Breaks complex commands into sequential steps with dependency tracking |
| **Habit & Routine Detection** | Mines recurring daily app sequences (e.g. Gmail $\to$ Calendar $\to$ Slack at 9 AM) and offers one-click automated routines |
| **Re-Evaluation** | Monitors execution results and dynamically replans when steps fail |
| **Compound Intent Guard** | Smart detection of multi-action commands (e.g. "open WhatsApp *and* send message") |
| **Contact Disambiguation** | 4-tier contact resolution with fuzzy matching and relationship aliases ("call dad") |

### 🛠️ On-Device Model Manager (LiteRT-LM)
| Capability | Description |
|------------|-------------|
| **Background Downloader** | Real network downloads (via WorkManager) with Pause/Resume, cellular support, speed tracking, and ETA |
| **Secure Authentication** | Direct Android Keystore AES-GCM token storage to securely fetch gated Hugging Face models |
| **Integrity Verification** | Computes SHA-256 hashes and verifies LiteRT engine loading compatibility before marking READY |
| **Local Model Import** | Direct offline importing of catalog or freestanding custom `.task` / `.litertlm` files with JNI verification checks |

### 📱 Full Device Control
| Action | Examples |
|--------|----------|
| **System** | Brightness, WiFi, Bluetooth, Flashlight, DND, Volume, Screenshot |
| **Communication** | WhatsApp messages, Telegram messages/channels (`@user`), Calls, SMS, Email drafts |
| **Routines** | Morning briefings, agenda summaries, automated macro sequences |
| **Productivity** | Screen extraction ("Read & Remember"), Alarms, Timers, Reminders, Calendar events, Notes |
| **Navigation** | Google Maps directions, Uber/Ola booking |
| **Media** | Play/pause music, YouTube search, camera |
| **Finance** | UPI payments, bill splitting, currency conversion |
| **Smart Home** | Google Home device control |

### 👁️ Vision Engine & Screen Understanding
Captures screenshots via Accessibility API and feeds them to vision-capable LLMs for real-time screen analysis and **"Read & Remember"** multimodal meeting/note extraction. Falls back to accessibility tree text-scraping on older devices.

### 🗄️ 4-Tier Personal Knowledge Graph

```
┌─────────────────────────────────────────────────────────────┐
│                 Personal Knowledge Graph                    │
├──────────────┬──────────────┬────────────────┬──────────────┤
│ ⚡ Level 1   │  🧠 Level 2  │   📈 Level 3   │  🔒 Level 4  │
│  Temporary   │  Long-Term   │    Learned     │  Sensitive   │
│   (Active    │  (Explicit   │    Patterns    │ (Keystore    │
│    Plan)     │    Facts)    │  (Inferences)  │  Encrypted)  │
└──────────────┴──────────────┴────────────────┴──────────────┘
```

### 🎙️ Voice Interface
- **Offline wake word** detection — say *"OpenDroid"* to activate
- **Speech-to-text** for hands-free commands
- **Text-to-speech** with ElevenLabs premium voice support

### 🎨 Premium UI
Built with **Jetpack Compose** featuring a futuristic glassmorphic design:
- Deep navy (`#080C10`) + Neon green (`#00FF88`) color system
- Pulsing audio orb animation during listening
- Live latency benchmarks for each provider
- Dark mode by default

### 🎬 Meet OpenDroid in 3D

<p align="center">
  <img src="assets/gemini_generated_video_90af62cc.mp4" alt="OpenDroid 3D Greeting" width="400px">
</p>

<p align="center">
  <em>OpenDroid saying hi — rendered in 3D!</em>
</p>

> **Note:** If the video doesn't play inline on GitHub, [click here to download and watch it](assets/gemini_generated_video_90af62cc.mp4).

### 📸 Screenshots

<p align="center">
  <img src="assets/screenshot/Screenshot_20260528-234508_OpenDroid.png" alt="Chat Screen" width="220px">
  &nbsp;&nbsp;
  <img src="assets/screenshot/Screenshot_20260528-234521_OpenDroid.png" alt="Plan Engine" width="220px">
  &nbsp;&nbsp;
  <img src="assets/screenshot/Screenshot_20260528-234535_OpenDroid.png" alt="Persistent Memory" width="220px">
  &nbsp;&nbsp;
  <img src="assets/screenshot/Screenshot_20260528-234615_OpenDroid.png" alt="Set Alarm" width="220px">
</p>

<p align="center">
  <em>Chat &bull; Plan Engine &bull; Memory System &bull; Alarm Control</em>
</p>

---

## 🏗️ Architecture

Clean architecture with **Dagger-Hilt** dependency injection:

```
com.opendroid.ai
│
├── 🤖 accessibility/      App automators (WhatsApp, SMS, Calls)
├── ⚡ actions/             60+ action executors across 10 modules
├── 🧠 core/
│   ├── agent/              AgentLoop, PlanManager, IntentClassifier, VisionEngine
│   ├── llm/                13 LLM providers, fallback chain, prompt engine
│   ├── memory/             4-tier memory system + notification intelligence
│   ├── security/           Direct Keystore provider credentials + legacy plaintext migration
│   ├── service/            Foreground service, notification listener, boot receiver
│   └── voice/              Wake word, speech recognition, TTS engine
│
├── 💾 data/
│   ├── db/                 Room database (7 DAOs, 7 entities, 3 migrations)
│   ├── models/             Unified data models (Plan, Memory, ChatMessage)
│   └── repository/         Repositories backed by Room & DataStore
│
├── 💉 di/                  Hilt modules (App, Database, LLM)
└── 🎨 ui/
    ├── theme/              Glassmorphic design system
    ├── screens/            16 screens (Chat, Plan, Memory, Settings, etc.)
    ├── viewmodel/          8 ViewModels
    └── components/         Reusable Compose components
```

---

## 🔌 Supported LLM Providers

OpenDroid supports **13 LLM providers** with automatic failover:

| Provider | Models | Type |
|----------|--------|------|
| 🟢 **Google Gemini** | Gemini 2.0 Flash, Pro, Nano | Cloud + On-device |
| 🟣 **Anthropic Claude** | Claude Sonnet 4, Opus 4 | Cloud |
| 🔵 **OpenAI** | GPT-4o, GPT-4.1, o3 | Cloud |
| ⚡ **Groq** | LLaMA 3, Mixtral (ultra-fast) | Cloud |
| 🔷 **DeepSeek** | DeepSeek V3, R1 | Cloud |
| 🟠 **Mistral AI** | Mistral Large, Medium | Cloud |
| 🌐 **OpenRouter** | 200+ models via unified API | Cloud |
| 🤝 **Together AI** | Open-source model hosting | Cloud |
| 🔴 **Cohere** | Command R+ | Cloud |
| 🐙 **GitHub Copilot** | GPT-4.1, Claude via Copilot API | Cloud |
| 🟩 **Opencode-Go** | Beam Free and other OpenCode Go models | Cloud |
| 🏠 **Ollama** | Any local model (LLaMA, Phi, etc.) | Local |
| 🔧 **Custom OpenAI** | Any OpenAI-compatible endpoint | Self-hosted |

> **Smart Fallback**: If your primary provider fails, OpenDroid automatically tries the next available provider in the chain.

---

## ⚡️ Getting Started

### Prerequisites
- **JDK 21** — not newer. The project compiles against Java 21 (`jvmToolchain(21)`). `gradle/gradle-daemon-jvm.properties`
  makes `./gradlew` select an installed JDK 21 automatically, so you do not have to
  change `JAVA_HOME` — but a JDK 21 must be installed.
- **Android SDK 35** (Android 15)

### Build & Install

```bash
# Clone the repository
git clone https://github.com/JMAN730/opendroid.git
cd opendroid

# Build debug APK
./gradlew assembleDebug

# APK output location
# → app/build/outputs/apk/debug/app-debug.apk
```

### Required Permissions

On first launch, OpenDroid will guide you through granting:

| Permission | Why |
|------------|-----|
| 🔓 **Accessibility Service** | UI automation, screen reading, app control |
| ⚙️ **Write Settings** | Toggle WiFi, Bluetooth, brightness |
| 🎤 **Record Audio** | Wake word detection & voice commands |
| 🔔 **Notification Access** | Smart notification reading & auto-reply |
| 📱 **Post Notifications** | Foreground service status |

### Configure LLM

In **Settings**, add your API key for any supported provider. OpenDroid works best with:
- **Gemini** (free tier available)
- **Groq** (fastest inference)
- **Ollama** (fully offline)

---

## 🔒 Security

Found a vulnerability? Please report it responsibly.
See [SECURITY.md](docs/SECURITY.md) for details.

---

## ⭐ Star History


<a href="https://www.star-history.com/?repos=JMAN730%2Fopendroid&type=date&legend=top-left">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=JMAN730/opendroid&type=date&theme=dark&legend=top-left" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=JMAN730/opendroid&type=date&legend=top-left" />
   <img alt="Star History Chart" src="https://api.star-history.com/chart?repos=JMAN730/opendroid&type=date&legend=top-left" />
 </picture>
</a>
 

---

## 📜 License

```
Copyright 2026 OpenDroid Contributors
Last Updated: August 18, 2026

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```


---

<p align="center">
  Made with ❤️ by <a href="https://github.com/JMAN730"><strong>JMAN730</strong></a>
</p>

<p align="center">
  <a href="https://github.com/JMAN730/opendroid">⭐ Star this repo</a> if OpenDroid has helped you!
</p>

Install GitHub Mobile for Android
GitHub Mobile for Android
JMAN730
opendroid
Repository navigation
Code
Issues
29
 (29)
Pull requests
5
 (5)
Releases
Find a release
v1.0.9 — Stability, Privacy & Safety Fixes
v1.0.9 — Stability, Privacy & Safety Fixes
Latest
@JMAN730 JMAN730 released this Nov 10
 v1.0.9
 d2e5f32
Important

v1.0.9 is signed with a new release key (certificate SHA-256 45e7e11c6476b4f21387db1809c66c769878416f3f311e71b286f2d77db1e165). If you have an earlier version installed, Android will refuse the update, so the old build must be uninstalled first. Uninstalling deletes all local app data, including conversations, memories, routines and saved API keys, and app backups are disabled, so there is no automatic way to restore it. Install this build only once you accept losing that data.

Current release. Sideload the APK for direct install, or use the AAB for Play Store distribution.

v1.0.9 is a stability, privacy and safety release: 50 fixes across actions, auto-reply, storage, on-device models, social, memory and MCP. v1.0.8 was never published as a GitHub release, so everything in the v1.0.8 notes also ships for the first time in this build.

Highlights since v1.0.8
🔒 Privacy & Security
Backups off again: android:allowBackup="false" is restored, and app files are excluded from device-to-device transfer (#241).
Level 4 secrets kept out of saved plans: sensitive plan parameters are kept out of the plans table (#240), and Level 4 label nodes are cleared, with collector errors passed through the stream wrapper (#237).
Workspace confinement: file actions are confined to the workspace, refuse its root (#243), stay on the chosen custom SAF folder (#244), and refuse copy, move or zip when the source and destination overlap (#242).
MCP server hardening: request headers are capped, and requests get a deadline and a bounded worker pool (#249). The MCP store no longer resets when decryption fails (#248).
📲 Actions & Messaging
PAY_UPI is no longer reported as sent, and its recipient and amount are validated (#206).
WhatsApp: links carry the number's country code in E.164 (#208), the empty-input check uses WhatsApp's own hint, and fallbacks no longer re-send unconfirmed messages (#209). An open SMS composer counts as a hand-off, so the WhatsApp fallback can't send the message twice (#212).
Calls & contacts: video calls go through the contact picker, saved picks are re-checked, and # is kept in tel URIs (#207).
TYPE_TEXT no longer wipes a field it found by its own text (#210).
Do Not Disturb turns on with the priority filter instead of total silence (#213).
💬 Auto-Reply & Notifications
Never replies through another conversation's notification (#214) and never replies into group conversations (#217).
Pending replies are cancelled when you answer by hand (#218). Private context is kept out of the auto-reply prompt (#220).
AUTO_REPLY_TOGGLE applies to every channel and the global switch (#223). The SMS toggle is limited to SMS apps (#215). Contact lookups are keyed on the app, not the bare name (#222).
A pending settings edit is saved when you leave the screen (#219).
Notification history is pruned after 30 days and the history screen is capped (#216). Learned patterns stay in fixed rows and are cleared with the history (#225). The learned profile is kept out of READ_NOTIFICATIONS results (#224).
🧠 On-Device & Cloud Models
On-device engine use is serialized under one mutex (#232). Decoding stops at the output cap (#231). The token estimate is more conservative, though still a heuristic (#230).
The on-device planning prompt goes to the model unrewritten (#233). Only requests marked as planning are rewritten, not ones matched by prompt text (#221).
RAM tiers are judged by what phones report, not advertised GB (#234).
A stopped download keeps its partial file and releases the LiteRT engine (#236). Delete Unused Models keeps the selected on-device model (#235).
Cloud provider responses are parsed without trusting their shape (#227). A huge Retry-After no longer overflows into an immediate retry (#226). An unknown saved provider fails instead of routing to Gemini (#229).
Settings: a model pick is saved for the provider it was picked for (#238), and non-secret settings still save while credentials are unreadable (#228).
🌐 Social
YouTube publish and YouTube/LinkedIn replies fail visibly instead of faking success (#245).
Publish and reply are idempotent across cancellation (#239).
Send permissions are enforced and the right account is picked (#246). Refresh, re-sync triage, inbox replies and smaller bugs are fixed (#247).
Room migrations MIGRATION_9_10 and MIGRATION_10_11: the database schema goes from version 9 to 11, adding social_comments.accountId and social_interactions.replyTargetId and storing unreported metrics as unknown instead of 0.
🗂️ Memory, Routines & UI
Ordinary mentions of a spouse no longer overwrite the stored spouse name (#255). Contact picks are kept out of the prompt's user facts (#211). Startup cleanup no longer deletes user facts (#248).
Each detected routine keeps one memory (#253). Paused routines stay on the Routines screen (#250). Routine sections come from one flow, with geocoding kept off the main thread (#254).
The service stops instead of crashing when a foreground start is refused at boot (#252).
Stale contact pickers are closed, and speech stops on cancel (#251).
Release Assets
app-debug.apk — Debug build APK for developer testing & logging.
app-release.apk — Release APK (signed with V1+V2 signatures, ready to sideload).
app-debug.aab — Debug Android App Bundle.
app-release.aab — Release Android App Bundle.
Checksums (SHA-256)
app-debug.apk: 1ddf7efb22ed44e21f5ba60a48584207d9025370a4478a2d038bfca5c55443bb
app-release.apk: cafe14e8f36c13fb99233f5fbd82bc6a4f6f0f5a0d977242acb9387b5b015615
app-debug.aab: 61a7452a4e545a14829b8605eeaffdf04275e0b1e1cbadab6e339e3b3a5b59a5
app-release.aab: 98ef49f2fd7039441837ec9269a1b71fa4519fe93503bbfa812b0b3966d6c98f
Build Configuration
Package: com.opendroid.aiagent
Version Code: 10
Version Name: 1.0.9
Min SDK: 26 (Android 8.0)
Target SDK: 36 (Android 16)