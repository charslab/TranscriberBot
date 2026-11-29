# Commands Reference

A quick reference for all user-facing commands available in [`@Transcriber_bot`](https://t.me/Transcriber_bot).

> **Permissions note:** In **private chats** and **channels**, all commands below work directly. In **groups and supergroups**, commands can only be executed by **group administrators** (including anonymous admins).

---

## General Commands

| Command | Description |
| :--- | :--- |
| `/start` | Displays the welcome message, usage overview, and list of language commands. Initializes chat settings if this is your first interaction. |
| `/help` | Alias of `/start` — shows the welcome message and language list again. |
| `/lang` | Shows the speech-recognition language currently configured for this chat. |
| `/premium` | Shows your current plan (**Free** or **Premium**) and a button to join the Premium channel. |
| `/privacy` | Displays the bot's privacy policy and explains how media and chat settings are handled. |
| `/rate` | Sends the link to rate and review the bot on Store Bot. |
| `/donate` | Displays PayPal and cryptocurrency (BTC, ETH, LTC) options to support the bot. |

---

## Media Feature Toggles

Feature settings are saved independently for each chat.

| Command | Default (Private) | Default (Group / Channel) | Description |
| :--- | :--- | :--- | :--- |
| `/enable_voice` | Enabled | Enabled | Enables transcription of voice messages, audio files, video notes, and supported audio/video documents. |
| `/disable_voice` | Enabled | Enabled | Disables all audio and video transcription in the chat. |
| `/enable_photos` | Always active* | Disabled | Enables offline OCR text extraction from photos in groups/channels. |
| `/disable_photos` | Always active* | Disabled | Disables OCR text extraction from photos in groups/channels. |
| `/enable_qr` | Always active* | Disabled | Enables offline QR code detection from photos in groups/channels. |
| `/disable_qr` | Always active* | Disabled | Disables QR code detection from photos in groups/channels. |

*\*In private chats, QR code scanning and OCR are always active when you send a photo, regardless of toggle state.*

---

## Language Commands

Send any of the following **24 commands** to set the transcription language for the current chat:

| Command | Language | Locale Code | Bot UI Translated? |
| :--- | :--- | :--- | :--- |
| `/arabic` | Arabic | `ar-EG` | No (English UI) |
| `/catalan` | Catalan | `ca-ES` | No (English UI) |
| `/chinese` | Chinese (Simplified) | `zh-CN` | No (English UI) |
| `/chinese_hong_kong` | Chinese (Hong Kong) | `zh-HK` | No (English UI) |
| `/chinese_traditional` | Chinese (Traditional) | `zh-TW` | No (English UI) |
| `/danish` | Danish | `da-DK` | No (English UI) |
| `/dutch` | Dutch | `nl-NL` | No (English UI) |
| `/english` | English (US) | `en-US` | Yes |
| `/english_uk` | English (UK) | `en-GB` | Yes (default EN) |
| `/english_us` | English (US) | `en-US` | Yes |
| `/finnish` | Finnish | `fi-FI` | No (English UI) |
| `/french` | French | `fr-FR` | No (English UI) |
| `/german` | German | `de-DE` | Yes |
| `/italian` | Italian | `it-IT` | Yes |
| `/japanese` | Japanese | `ja-JP` | No (English UI) |
| `/korean` | Korean | `ko-KR` | No (English UI) |
| `/norwegian` | Norwegian (Bokmal) | `nb-NO` | No (English UI) |
| `/polish` | Polish | `pl-PL` | No (English UI) |
| `/portuguese` | Portuguese (Portugal) | `pt-PT` | No (English UI) |
| `/portuguese_brazil` | Portuguese (Brazil) | `pt-BR` | Yes |
| `/russian` | Russian | `ru-RU` | No (English UI) |
| `/spanish` | Spanish | `es-ES` | Yes |
| `/swedish` | Swedish | `sv-SE` | No (English UI) |
| `/turkish` | Turkish | `tr-TR` | No (English UI) |

---

## Interactive Controls

| Control | Where It Appears | Action |
| :--- | :--- | :--- |
| **`Stop`** button | Below in-progress multi-chunk transcriptions | Immediately cancels the ongoing transcription and marks the message with `[Stopped]`. |
| **`Join`** button | Below the `/premium` response | Opens the invite link for the TranscriberBot Premium channel. |

---

For detailed usage instructions and examples, see the **[User Guide](user-guide.md)**.
