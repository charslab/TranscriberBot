# Contributing to TranscriberBot

Thank you for your interest in contributing to **TranscriberBot**! Contributions of all kinds — bug fixes, new features, documentation improvements, and UI translations — are welcome.

---

## Adding or Updating UI Translations

Bot UI strings live in XML files under [`values/`](values/):

- [`values/strings.xml`](values/strings.xml) — Default English strings (`lang="default"`)
- [`values/strings_it-IT.xml`](values/strings_it-IT.xml) — Italian
- [`values/strings_de-DE.xml`](values/strings_de-DE.xml) — German
- [`values/strings_es-ES.xml`](values/strings_es-ES.xml) — Spanish
- [`values/strings_pt-BR.xml`](values/strings_pt-BR.xml) — Brazilian Portuguese

### How to Add a New UI Language
1. Copy [`values/strings.xml`](values/strings.xml) to `values/strings_<locale>.xml` using the exact locale code from [`config/app.json`](config/app.json) (e.g. `values/strings_fr-FR.xml`).
2. Update the root tag attribute:
   ```xml
   <resources lang="fr-FR">
   ```
3. Translate each `<string name="...">` entry while preserving:
   - Formatting tags: `{b}...{/b}`, `{i}...{/i}`, `{code}...{/code}` (converted to HTML `<b>`, `<i>`, `<code>` at load time).
   - Placeholders: `{lang}`, `{languages}`, `{0}`, `{language}`, `{invite_url}`.
4. **Hot reload:** The resource loader monitors `values/` via `watchdog`, so edited or newly created `strings_*.xml` files are picked up automatically while testing locally without restarting the bot.

> **Fallback behavior:** Any string key omitted from a localized file automatically falls back to `values/strings.xml` (English).

---

## Project Structure

```text
src/
├── main.py                      # Entry point (config, logging, resources, DB, Sentry, bot)
├── antiflood/                   # Flood-detection module (initialized, currently not wired to handlers)
├── audiotools/                  # Wit.ai & Whisper transcription backends
├── config/                      # JSON configuration loader
├── database/                    # SQLite schema & TBDB helper methods
├── functional/                  # Small functional utility helpers
├── metaclass/                   # Singleton metaclass
├── phototools/                  # Offline OCR (tesserocr) & QR decoding (zbarlight)
├── resources/                   # XML string loader with watchdog hot-reload
├── tests/                       # Unit tests (e.g. test_db.py)
├── transcriberbot/
│   ├── bot.py                   # Telegram application setup & handler registration
│   ├── blueprints/              # Command, voice, photo, payment, message, and chat-member handlers
│   ├── filters/                 # ChatAdmin, BotAdmin, AllowedDocument, FromPrivate, Premium check
│   └── multiprocessing/         # Thread pool utilities
└── translator/                  # Legacy Yandex translation module (currently disabled)
```

---

## Development Setup & Testing

For full local environment setup (system packages, Python 3.12 virtual environment, and configuration files), follow the **[Self-Hosting Guide](docs/self-hosting.md#3-running-locally-with-virtualenv)**.

### Running Tests
From the repository root (with your virtual environment active):

```bash
pytest src/tests/
```

---

## Submitting Changes

1. Fork the repository and create a feature or fix branch from `master` (or `development`).
2. Keep pull requests focused and concise, and verify your changes locally before submitting.
3. Open a Pull Request describing what changed and why.
4. For bug reports or feature ideas, open a GitHub issue or reach out via [`@transcribersupport_bot`](https://t.me/transcribersupport_bot).
