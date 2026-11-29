# TranscriberBot

[![Bot](https://img.shields.io/badge/Bot-@Transcriber__bot-0d86d7.svg)](https://t.me/Transcriber_bot)
[![News](https://img.shields.io/badge/News-@Transcriber__botNewsChannel-0d86d7.svg)](https://t.me/Transcriber_botNewsChannel)
[![Support](https://img.shields.io/badge/Support-@transcribersupport__bot-0d86d7.svg)](https://t.me/transcribersupport_bot)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)

**TranscriberBot** is an open-source Telegram bot that transcribes **voice messages, audio files, video notes, and audio/video documents** into text, and extracts **QR codes** and **text (OCR)** from images — in private chats, groups, and channels.

---

## Features

- **Audio & Video Transcription** — Supports Telegram voice notes, audio files, round video notes, and document attachments (`.3gpp`, `.m4a`, `.ogg`, `.ogx`, `.opus`, `.wav`, `.avi`, `.mkv`, `.mp4`, `.ogv`, `.webm`) up to 20 MB.
- **Live Streaming & Stop Control** — Updates transcriptions progressively chunk by chunk, splits long texts automatically across replies, and provides an inline **Stop** button to cancel ongoing tasks.
- **24 Languages + Localized UI** — Per-chat speech recognition across 24 languages (with 5 translated bot UI languages: English, Italian, German, Spanish, and Brazilian Portuguese).
- **Offline QR Code & OCR** — Decodes QR codes and extracts text from images offline using `zbarlight` and Tesseract OCR, with independent toggles for groups and channels.
- **Free & Premium Backends** — Uses Wit.ai on the Free plan and Whisper (up to 10 minutes per file, with automatic Wit.ai fallback) on the Premium plan (`/premium`).
- **Privacy First** — Media files are deleted immediately after processing; only the Telegram `chat_id` and per-chat preferences are stored.

---

## Using the Bot on Telegram

1. Open [`@Transcriber_bot`](https://t.me/Transcriber_bot) and press **Start** (or add it to a group/channel).
2. Send or forward any voice message, audio/video file, or photo.
3. Switch languages anytime with commands like `/english`, `/italian`, `/spanish`, or check the active language with `/lang`.

### User Documentation
- **[User Guide](docs/user-guide.md)** — Full walkthrough of all features, group setup, Free vs. Premium, and privacy.
- **[Commands Reference](docs/commands.md)** — Complete list of user commands, permission rules, and all 24 language commands.
- **[FAQ & Troubleshooting](docs/faq.md)** — Solutions to common questions and limits.

---

## Self-Hosting & Contributing

Want to run your own instance or contribute to the project?

- **[Self-Hosting, Configuration & Administration](docs/self-hosting.md)** — Docker (`ghcr.io` / `run.sh`) and Python `virtualenv` setup, `config/*.json` reference, bot admin commands (`/users`, `/stats`, `/broadcast`), and Whisper backend integration.
- **[Contributing Guide](CONTRIBUTING.md)** — Project structure, running tests, adding UI translations (`values/strings_*.xml`), and submitting Pull Requests.
- **[Documentation Hub](docs/README.md)** — Index of all guides.

---

## Support & License

- **News & Updates:** [`@Transcriber_botNewsChannel`](https://t.me/Transcriber_botNewsChannel)
- **Support & Feedback:** [`@transcribersupport_bot`](https://t.me/transcribersupport_bot)
- **License:** Distributed under the [GNU General Public License v3.0](LICENSE).
