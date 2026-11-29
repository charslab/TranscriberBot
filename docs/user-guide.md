# TranscriberBot User Guide

**TranscriberBot** ([`@Transcriber_bot`](https://t.me/Transcriber_bot)) is a Telegram bot that converts **voice messages, audio files, video notes, and audio/video documents** into text, and extracts **QR codes** and **text (OCR)** from images.

You can use it directly in a **private chat** or add it to **groups and channels**.

---

## Table of Contents

1. [Getting Started](#1-getting-started)
2. [Transcribing Audio & Video](#2-transcribing-audio--video)
3. [Choosing a Language](#3-choosing-a-language)
4. [Scanning Images (QR Codes & OCR)](#4-scanning-images-qr-codes--ocr)
5. [Using TranscriberBot in Groups & Channels](#5-using-transcriberbot-in-groups--channels)
6. [Free vs. Premium Plans](#6-free-vs-premium-plans)
7. [Privacy & Data Handling](#7-privacy--data-handling)
8. [Support, Feedback & Donations](#8-support-feedback--donations)

---

## 1. Getting Started

### In a Private Chat
1. Open [`@Transcriber_bot`](https://t.me/Transcriber_bot) on Telegram and tap **Start** (or send `/start`).
2. The bot automatically detects your Telegram client language (defaulting to US English if unavailable) and displays the welcome message with the list of supported languages.
3. Forward or send any voice message, audio file, video note, supported media document, or photo — the bot replies directly with the transcribed text or decoded content.

### In a Group or Channel
1. Add `@Transcriber_bot` to your group or channel.
2. In groups, make sure the bot can read messages (Telegram Privacy Mode / group permissions) so it can detect media sent by members.
3. Configure the chat language and desired features using the commands listed below.

> **Tip:** Send `/help` at any time to display the welcome message and language list again.

---

## 2. Transcribing Audio & Video

### Supported Media Types
TranscriberBot automatically transcribes the following media when voice transcription is enabled (on by default):

- **Voice messages** (recorded in Telegram or forwarded from other chats)
- **Audio files** (sent as Telegram Audio)
- **Video notes** (round Telegram video messages)
- **Audio & video documents** (sent as files, excluding GIFs/animations) with these extensions:
  - **Audio**: `.3gpp`, `.m4a`, `.ogg`, `.ogx`, `.opus`, `.wav`
  - **Video**: `.avi`, `.mkv`, `.mp4`, `.ogv`, `.webm`

### How Transcription Works
1. When you send or forward a supported media file, the bot replies with a status message:
   > `Transcribing... (wit, lang: en-US)` *(or `whisper` for Premium users)*
2. **Progressive updates:** Longer recordings are processed in chunks and the bot updates its reply live with progress markers (e.g. `[1/4]`, `[2/4]`) until finished.
3. **Long text splitting:** Telegram messages have a length limit. If a transcription exceeds ~4,000 characters, the bot automatically continues in a new reply starting with **`[continues]:`**.
4. **Group formatting:** In group chats, transcriptions are prefixed with **`Text:`** for clarity.

### Stopping a Transcription
While a multi-chunk transcription is in progress, a **`Stop`** button appears underneath the bot's message. Tap **`Stop`** to cancel the task immediately — the text transcribed so far is preserved and marked with **`[Stopped]`**.

### Limits & Queue
- **Maximum file size:** **20 MB** per file. If a file is larger, the bot replies with an error indicating the limit.
- **Queueing:** During peak traffic, incoming files are automatically queued and processed as soon as a slot becomes available.

### Turning Audio Transcription On or Off
Voice/audio transcription is **enabled by default** in every chat.
- Disable it: `/disable_voice`
- Re-enable it: `/enable_voice`

---

## 3. Choosing a Language

Language settings are stored **per chat** (so your private chat and each group can have different languages).

- **Check the current language:** Send `/lang` to see the active language code (e.g. `en-US`, `it-IT`).
- **Change the language:** Send one of the 24 language commands, for example `/english`, `/italian`, `/spanish`, `/german`, or `/french`.

See the complete list of all 24 speech-recognition languages in the [Commands Reference](commands.md#language-commands).

### Bot Interface Language
System messages from the bot (such as welcome messages, status updates, and errors) are localized in **5 languages**:
- English (default)
- Italian (`it-IT`)
- German (`de-DE`)
- Spanish (`es-ES`)
- Brazilian Portuguese (`pt-BR`)

For all other transcription languages, bot messages fall back to English while speech recognition still uses your selected language.

---

## 4. Scanning Images (QR Codes & OCR)

When you send a photo to TranscriberBot, it processes the image **offline** on the server in two steps:

1. **QR Code Detection (priority):** The bot first checks whether the image contains a QR code. If found, it replies immediately with **`QR Code found:`** followed by the decoded text or URL.
2. **Text Recognition (OCR):** If no QR code is found (or if QR scanning is disabled), the bot runs Optical Character Recognition (OCR) and replies with **`Recognized Text:`** followed by the extracted text. If no text is detected, it replies with `No text recognized`.

### Behavior: Private Chat vs. Groups & Channels

| Chat Type | QR Code Scanning | Image Text (OCR) |
| :--- | :--- | :--- |
| **Private Chat** | Always active | Always active |
| **Group / Channel** | **Off by default** (`/enable_qr` / `/disable_qr`) | **Off by default** (`/enable_photos` / `/disable_photos`) |

> **Why are photo features off by default in groups?** To avoid cluttering busy group chats whenever members share photos or memes. Group admins can turn QR scanning and/or OCR on independently at any time.

---

## 5. Using TranscriberBot in Groups & Channels

### Who Can Run Commands?
- **Private chats:** All commands work directly.
- **Groups & supergroups:** Commands are restricted to **group administrators** (including anonymous group admins). Regular members can still send voice messages, audio, video, or photos for the bot to transcribe, but cannot change bot settings.
- **Channels:** Commands posted in channels are accepted directly.

### Recommended Group Setup
1. Add `@Transcriber_bot` to your group.
2. As a group admin, set the group's primary language (e.g. `/english` or `/italian`).
3. Leave voice transcription enabled (default), or disable it with `/disable_voice` if you only want image tools.
4. Optionally enable photo OCR (`/enable_photos`) and/or QR code detection (`/enable_qr`).

---

## 6. Free vs. Premium Plans

Send `/premium` to check your current plan (**Free** or **Premium**) and get the **`Join`** button for the Premium channel.

| Feature | Free Plan | Premium Plan |
| :--- | :--- | :--- |
| **Transcription Engine** | Wit.ai | **Whisper** (higher accuracy) |
| **Audio Duration Limit (Whisper)** | — | Up to **10 minutes** (600 seconds) |
| **Fallback Behavior** | — | Automatically falls back to Wit.ai for audio longer than 10 minutes or if Whisper is unavailable |
| **How to Activate** | Default for all users | Join the Premium channel via `/premium` |

> **Note for Channels:** Premium status is verified against the sender's Telegram account. Anonymous channel posts do not have an associated user account and therefore use the Free backend.

---

## 7. Privacy & Data Handling

Send `/privacy` inside Telegram at any time to read the privacy notice. In summary:

- **No media or message content is stored.** Voice notes, audio/video files, and photos are deleted immediately after processing.
- **Minimal metadata only:** The bot stores only your Telegram `chat_id` and your chosen chat settings (language, feature toggles, and active status).
- **Audio processing:** Voice and audio files are sent to [Wit.ai](https://wit.ai/terms) (or the Whisper transcription backend for Premium users) solely for transcription and deleted immediately afterwards.
- **Image processing:** QR code scanning and OCR are performed **offline** on the bot server, and images are deleted immediately after recognition.

---

## 8. Support, Feedback & Donations

- **Need help or want to contact the developers?** Message [`@transcribersupport_bot`](https://t.me/transcribersupport_bot).
- **Stay updated:** Subscribe to [`@Transcriber_botNewsChannel`](https://t.me/Transcriber_botNewsChannel).
- **Rate the bot:** Send `/rate` for the Store Bot feedback link.
- **Support the project:** Send `/donate` to get PayPal and cryptocurrency (BTC, ETH, LTC) donation details that help cover server and development costs.

---

### Next Steps
- Looking for a quick lookup? Check the **[Commands Reference](commands.md)**.
- Something not working as expected? Read the **[FAQ & Troubleshooting](faq.md)**.
