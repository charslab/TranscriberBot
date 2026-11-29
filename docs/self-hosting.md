# Self-Hosting, Configuration & Administration

This guide explains how to configure, deploy, and administer your own instance of **TranscriberBot** using either **Docker** or a local **Python virtual environment**.

---

## Table of Contents

1. [Configuration Files](#1-configuration-files)
2. [Running with Docker](#2-running-with-docker)
3. [Running Locally with virtualenv](#3-running-locally-with-virtualenv)
4. [Bot Administration](#4-bot-administration)
5. [Whisper Backend Integration (Premium)](#5-whisper-backend-integration-premium)

---

## 1. Configuration Files

All configuration files live in the [`config/`](../config/) directory and are loaded automatically at startup.

### `config/telegram.json` (Required)
1. Create a bot via [`@BotFather`](https://t.me/BotFather) and copy the bot token.
2. Edit [`config/telegram.json`](../config/telegram.json):

```json
{
  "username": "YOUR_BOT_USERNAME",
  "token": "YOUR_BOT_TOKEN",
  "admins": [
    "YOUR_TELEGRAM_USER_ID"
  ]
}
```

- `admins`: array of Telegram numeric user IDs authorized to run [Bot Administrator commands](#4-bot-administration).

### `config/wit.json` (Required for Free Transcription)
1. Create an app and obtain a Server Access Token on [Wit.ai](https://wit.ai/docs/quickstart) for each language you want to support.
2. Edit [`config/wit.json`](../config/wit.json) mapping locale codes to Wit.ai API tokens:

```json
{
  "en-US": "WIT_TOKEN_FOR_ENGLISH_US",
  "it-IT": "WIT_TOKEN_FOR_ITALIAN"
}
```

Any locale configured under `languages` in `config/app.json` needs a corresponding token in `config/wit.json` to transcribe via Wit.ai.

### `config/app.json` (Core Application Settings)
Controls paths, supported languages, media limits, OCR, and the optional Whisper backend. Key fields in [`config/app.json`](../config/app.json):

| Key | Default | Description |
| :--- | :--- | :--- |
| `database` | `data/database.db` | Path to the SQLite database file. |
| `media_path` | `media` | Temporary directory where downloaded audio/photos are stored during processing (files are deleted immediately after). |
| `languages` | 24 languages | Map of Telegram command names (without `/`) to locale codes (e.g. `"english": "en-US"`). |
| `voice_max_threads` | `30` | Maximum number of concurrent audio/video transcription tasks before new requests wait in queue. |
| `photos_max_threads` | `10` | Photo worker pool size. |
| `max_media_voice_file_size` | `20971520` | Maximum allowed media file size in bytes (20 MB). |
| `audio_ext` / `video_ext` | 6 audio / 5 video | Allowed file extensions when audio/video files are sent as Telegram documents. |
| `ocr.tesseract_path` | `/usr/share/tesseract-ocr/5/tessdata/` | Path to Tesseract `tessdata` directory. Adjust if your system installs Tesseract 4 or uses a custom path. |
| `whisper.api_endpoint` | `http://127.0.0.1:8000` | Base URL of the external Whisper transcription service used for Premium users. |
| `whisper.max_duration` | `600` | Maximum audio duration (in seconds) routed to Whisper before falling back to Wit.ai. |
| `logging.level` | `APP` | Log level (`APP` is custom level 25; standard Python levels like `INFO` or `DEBUG` also work). |

### `config/subscription.json` (Optional — Premium Plan)
Required if you want to enable the `/premium` command and Whisper backend gating:

```json
{
  "channel_id": -1001234567890,
  "premium_join_link": "https://t.me/+your_invite_link"
}
```

- `channel_id`: Telegram chat ID of the Premium channel. The bot must be able to check member status in this channel (add the bot as a channel administrator).
- `premium_join_link`: Invite link shown in the `/premium` message and inline **Join** button.

### `config/sentry.json` (Optional — Error Monitoring & Profiling)
Configures [Sentry](https://sentry.io/) telemetry in [`src/main.py`](../src/main.py):

```json
{
  "dsn": ""
}
```

Set `dsn` to your Sentry project DSN, or leave it empty (`""`) to disable Sentry reporting.

### `config/yandex.json` (Legacy / Unused)
Present in [`config/yandex.json`](../config/yandex.json) for historical reasons; the translation backend is currently disabled in code, so no Yandex key is required.

---

## 2. Running with Docker

Prebuilt container images are published to [GitHub Container Registry (`ghcr.io`)](https://github.com/charslab/TranscriberBot/pkgs/container/transcriberbot) from the `master` (`latest`) and `development` branches.

### Build & Run with `run.sh`
The included [`run.sh`](../run.sh) builds the image from [`Dockerfile`](../Dockerfile) and starts the container with persistent bind mounts for `data/`, `config/`, `values/`, and `media/`:

```bash
./run.sh
```

Alternatively, build the image standalone with [`build.sh`](../build.sh):

```bash
./build.sh
```

> **Editing configuration at runtime:** Because `config/`, `data/`, and `values/` are bind-mounted from the host directory, stop the container, update your JSON files in `config/`, and restart the container to apply changes. Changes to `values/strings*.xml` are hot-reloaded automatically.

---

## 3. Running Locally with virtualenv

Tested with **Python 3.12.0** on Ubuntu/Debian.

### 1. Install System Dependencies
```bash
sudo apt update
sudo apt install -y \
  build-essential \
  ffmpeg \
  tesseract-ocr \
  libtesseract-dev \
  libleptonica-dev \
  libzbar-dev \
  python3-dev
```

> Verify that `ocr.tesseract_path` in `config/app.json` matches your installed Tesseract `tessdata` path (e.g. `/usr/share/tesseract-ocr/5/tessdata/` or `/usr/share/tesseract-ocr/4.00/tessdata/`).

### 2. Create Virtual Environment & Install Python Packages
```bash
python3 -m venv transcriber-bot
source transcriber-bot/bin/activate
pip install -r requirements.txt
```

### 3. Start the Bot
Run `main.py` from inside the `src/` directory so relative paths to `../config` and `../values` resolve correctly:

```bash
cd src
python3 main.py
```

---

## 4. Bot Administration

Users whose numeric Telegram IDs are listed under `admins` in [`config/telegram.json`](../config/telegram.json) have access to three administrative commands (enforced by the `BotAdmin` filter):

| Command | Description |
| :--- | :--- |
| `/users` | Returns the total number of chats recorded in SQLite and the number of currently active chats. |
| `/stats` | Reports the number of audio files currently being processed, the number waiting in queue, and details (message ID, duration, UTC timestamp) for each active task. |
| `/broadcast <message>` | Sends an HTML-formatted message to every chat stored in the database (throttled at 0.1 seconds per chat) and reports `sent/total` upon completion. |

---

## 5. Whisper Backend Integration (Premium)

When a user is verified as a member of the Premium channel configured in [`config/subscription.json`](../config/subscription.json) and the audio duration does not exceed `whisper.max_duration` (default `600` seconds), TranscriberBot calls the Whisper HTTP service configured in [`config/app.json`](../config/app.json):

```text
GET {whisper.api_endpoint}/transcribe?file_id={basename}
```

- **Shared media directory:** The bot passes the downloaded filename (`os.path.basename(path)`) inside `media_path`. Your Whisper service must have read access to the same `media/` directory (for example via a shared volume or running on the same host with `--net=host` as in [`run.sh`](../run.sh)).
- **Response format:** Expects HTTP `200` with the plain-text transcription in the response body. Responses longer than 4,000 characters are automatically chunked.
- **Automatic fallback:** If the Whisper endpoint returns a non-200 status or raises an exception, TranscriberBot automatically falls back to Wit.ai.

---

## Next Steps
- Want to contribute code or add a new UI translation? See **[CONTRIBUTING.md](../CONTRIBUTING.md)**.
