# FAQ & Troubleshooting

Answers to the most common questions about using [`@Transcriber_bot`](https://t.me/Transcriber_bot).

---

## Groups & Permissions

### Why is the bot ignoring my commands in a group?
In groups and supergroups, TranscriberBot only responds to commands sent by **group administrators**. Ask a group admin to run the configuration command (such as setting the language or enabling photo recognition).

### Why doesn't the bot read photos or QR codes in my group?
To avoid spamming group chats, photo OCR and QR code scanning are **disabled by default** in groups and channels. A group admin needs to enable them explicitly:
- `/enable_photos` — turn on text extraction (OCR)
- `/enable_qr` — turn on QR code scanning

In private chats, both features are always active.

### The bot isn't transcribing voice messages in my group. What should I check?
1. Make sure voice transcription hasn't been disabled — an admin can run `/enable_voice`.
2. Ensure the bot is still a member of the group and has permission to read messages and send replies.
3. Check the selected language with `/lang` to confirm it matches the spoken language.

---

## Audio & Video Transcription

### What file formats are supported?
- Telegram **voice messages**, **audio files**, and **video notes**.
- **Document attachments** with extensions:
  - Audio: `.3gpp`, `.m4a`, `.ogg`, `.ogx`, `.opus`, `.wav`
  - Video: `.avi`, `.mkv`, `.mp4`, `.ogv`, `.webm`

GIFs and Telegram animations are intentionally ignored.

### Why did I get a "file is too big" error?
TranscriberBot enforces a **20 MB** maximum file size per audio or video file (aligned with Telegram's standard Bot API download limit). For larger recordings, compress the audio (e.g. to `.opus`, `.ogg`, or `.m4a`) or split it into smaller parts before sending.

### How can I stop a long transcription?
While a multi-part transcription is running, tap the **`Stop`** button underneath the bot's reply. The bot cancels the remaining chunks immediately and appends **`[Stopped]`** to whatever text was already transcribed.

### Why was my transcription split into multiple messages?
Telegram caps individual messages at 4,096 characters. Whenever a transcription grows past ~4,000 characters, TranscriberBot automatically continues in a reply message prefixed with **`[continues]:`**.

### Why does the transcription look inaccurate or in the wrong language?
Speech recognition depends on the language configured for that chat. Run `/lang` to check the active language and switch it with the appropriate command (e.g. `/english`, `/italian`, `/spanish`). See the full list in the [Commands Reference](commands.md#language-commands).

### What does "Could not transcribe audio" mean?
This can happen if the audio is silent, heavily distorted, corrupted, or if the upstream speech-recognition service returned an error. Try resending the audio or checking that the selected language matches the recording.

---

## Images, QR Codes & OCR

### What happens if an image contains both a QR code and text?
QR code detection runs **first**. If a QR code is detected (and QR scanning is enabled), the bot returns the decoded QR content and stops without running OCR. In groups, you can disable QR scanning with `/disable_qr` if you only want OCR.

### Why did the bot reply "No text recognized" on my picture?
The offline OCR engine (Tesseract) could not extract readable text from the image. Results are best on high-contrast, sharp, upright text (such as screenshots or clear photos of printed pages). Handwritten or heavily skewed text may not be recognized.

---

## Free vs. Premium

### What is the difference between Free and Premium?
- **Free** uses **Wit.ai** for speech-to-text.
- **Premium** uses **Whisper** for audio up to **10 minutes** (600 seconds), offering improved transcription quality.

Send `/premium` to see your active plan and how to join the Premium channel.

### I'm a Premium user — why did my audio say `(wit, ...)` instead of `(whisper, ...)`?
There are three cases where a Premium user's audio is processed with Wit.ai:
1. The audio is **longer than 10 minutes** (600 seconds), which exceeds the Whisper duration cap.
2. The Whisper backend encountered a temporary error, and the bot **automatically fell back** to Wit.ai so your transcription still completes.
3. The message was posted as an **anonymous channel post**, where Telegram does not provide a user ID to verify Premium membership.

---

## Privacy & Support

### Does TranscriberBot store my voice messages or photos?
No. Media files are downloaded temporarily only for processing and are **deleted immediately** after transcription or OCR/QR recognition completes. The bot only stores your Telegram `chat_id` and your chosen settings (language and feature toggles). Run `/privacy` inside the bot to view the policy at any time.

### Where can I report a bug or get help?
Contact the developers through [`@transcribersupport_bot`](https://t.me/transcribersupport_bot), or check [`@Transcriber_botNewsChannel`](https://t.me/Transcriber_botNewsChannel) for service updates.
