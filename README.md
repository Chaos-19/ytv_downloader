# ytv_downloader

A Telegram bot that downloads YouTube videos or entire playlists as MP3 audio or MP4 video and sends them back as a ZIP file, right in the chat.

[YouTube playlist or video] -> [Telegram bot] -> [ZIP with MP3/MP4 files]

## Features

- Whole playlists or single videos
- Choose audio (MP3) or video (MP4)
- Files are zipped and delivered in chat
- No database needed: temporary data lives in memory
- Modular handlers and services, easy to extend
- Error handling per command

## Tech stack

Python 3.10+, python-telegram-bot 21, yt-dlp, python-dotenv.

ffmpeg must be installed and on your PATH for MP3 extraction.

## Project layout

```
bot.py                 # app setup, handlers registration
config.py              # configuration
handlers/
  start.py             # /start
  help.py              # /help
  downloader.py        # format selection and download flow
  fetch_metadata.py    # video and playlist metadata
  echo.py, error.py    # fallbacks and error handling
services/
  youtube.py           # yt-dlp download and zip
  utils.py             # zip helpers
database/
  db.py                # in-memory temporary storage
```

## Getting started

1. Clone the repository:

```bash
git clone https://github.com/Chaos-19/ytv_downloader.git
cd ytv_downloader
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Create `.env` in the root:

```
BOT_TOKEN=your_telegram_bot_token_here
```

Get a token from [@BotFather](https://t.me/BotFather) on Telegram.

4. Run:

```bash
python bot.py
```

## Usage

1. Open the bot in Telegram and send `/start`.
2. Send a YouTube video or playlist URL.
3. Pick Audio (MP3) or Video (MP4).
4. Receive a ZIP with your files.

## License

MIT. See `LICENSE`.
