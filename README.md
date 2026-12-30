<div align="center">

# 🎵 Music Bot in Telegram (Python)

### The original Python GapMusic bot + FastAPI Mini App backend

**Generation 1 — the original Python edition** · v1.0.0

[![Live Demo](https://img.shields.io/badge/🌐_Live_Demo-gapmusic.mohammadcore.ir-7c3aed?style=for-the-badge)](https://gapmusic.mohammadcore.ir)
[![Telegram Bot](https://img.shields.io/badge/🤖_Telegram_Bot-@spotigap__bot-229ED9?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/spotigap_bot)
[![Android App](https://img.shields.io/badge/📱_Android_App-NYC_Player-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/NYCDevM/NYC-Player)

![Python](https://img.shields.io/badge/Python-3-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Telegram](https://img.shields.io/badge/python--telegram--bot-26A5E4?style=flat-square&logo=telegram&logoColor=white)

**[فارسی](README.fa.md)** · [Live Player](https://gapmusic.mohammadcore.ir) · [Telegram Bot](https://t.me/spotigap_bot) · [NYC Player (Android)](https://github.com/NYCDevM/NYC-Player)

</div>

---

## ✨ About

Part of the **GapMusic** platform — a Telegram music bot and Mini App player backed by a self-hosted archive of **14,000+ tracks** that grows every day. Search, stream, favorite and download songs right inside Telegram.

> ℹ️ This is an earlier generation of the project, kept public for reference. The current live version is [Site-GapMusic](https://github.com/NYCDevM/Site-GapMusic).

## 🚀 Features

- 🔎 Instant search across the archive (English & Persian titles)
- 🆕 Newest & 🏆 top songs, 🎲 random track picker
- ❤️ Personal favorites, 📩 song requests
- ▶️ In-browser streaming with seek (HTTP range) and cover art
- ⬇️ One-tap download / send-to-Telegram
- 🔎 Advanced search + inline search in any chat
- 💾 Auto-saves audio files posted in groups into the archive
- 📄 Paginated results
- 🔐 Telegram `initData` signature verification in the API

## 🧬 Project Evolution

| Generation | Repo | Stack |
|---|---|---|
| 1 | [Music-bot-in-Telegram](https://github.com/NYCDevM/Music-bot-in-Telegram) | Python + FastAPI |
| 2 | [mini-app-music-bot](https://github.com/NYCDevM/mini-app-music-bot) | Node.js + better-sqlite3 |
| 3 | [mini-app-music-bot-vol.2](https://github.com/NYCDevM/mini-app-music-bot-vol.2) | Node.js, Neo-Tokyo + lyrics |
| 4 (current) | [Site-GapMusic](https://github.com/NYCDevM/Site-GapMusic) | Node.js, live at gapmusic.mohammadcore.ir |
| 📱 Android | [NYC Player](https://github.com/NYCDevM/NYC-Player) | Kotlin + Jetpack Compose |

## 📡 API Overview

| Endpoint | Description |
|---|---|
| `GET /api/songs` | List / search songs |
| `GET /api/random` | Random track |
| `GET /api/stream/{uid}` | Stream audio |
| `POST /api/send/{uid}` | Send a song to the user's Telegram |

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Language | Python 3 |
| Bot framework | python-telegram-bot |
| API | FastAPI + Uvicorn |
| Database | JSON archive (songs_db.json) |
| Auth | Telegram Mini App initData verification |

## ⚙️ Running Locally

```bash
git clone https://github.com/NYCDevM/Music-bot-in-Telegram.git
cd Music-bot-in-Telegram
pip install fastapi uvicorn httpx python-telegram-bot
BOT_TOKEN=your_token python bot.py
BOT_TOKEN=your_token uvicorn app:app --port 8080
```

Environment (`.env`, placeholder values only — never commit real secrets):

```env
BOT_TOKEN=your_telegram_bot_token
MINI_APP_URL=https://your-domain.example
PORT=8080
```

> ⚠️ **Security note:** keep tokens in `.env` (git-ignored) or your host's secret manager, and revoke/rotate any token that has ever been exposed.

## 📁 Project Structure

```
Music-bot-in-Telegram/
bot.py            # Telegram bot (search, inline, auto-save)
app.py            # FastAPI Mini App backend
import_history.py # Archive import helper
songs_db.json     # Song archive
users.json
```

## 👤 Author

Built by **[Mohammad](https://github.com/NYCDevM)** — Computer Engineering student & Telegram bot developer.

- 🌐 Live player: [gapmusic.mohammadcore.ir](https://gapmusic.mohammadcore.ir)
- 🤖 Bot: [@spotigap_bot](https://t.me/spotigap_bot)
- 📱 Android app: [NYC Player](https://github.com/NYCDevM/NYC-Player)

---

<div align="center">

**GapMusic** — your music archive, inside Telegram 🎧

</div>
