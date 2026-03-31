# Telegram Funnel Bot Builder

Claude Code plugin that creates a complete Telegram sales funnel bot from your marketing texts.

## What it does

Takes 4 funnel messages (from [direct-funnel](https://github.com/darobots/direct-funnel) plugin or manually) and generates a working Telegram bot:

```
/start → Lead magnet → [delay] → Nudge → [delay] → Sales pitch → [delay] → CTA + Payment
```

## Features

- **4-message funnel** with configurable delays
- **Telegram Stars** payment integration
- **Card payment** with admin confirmation flow
- **Auto-restart recovery** — pending messages restored from DB
- **BotFather setup** — description, about, animation
- **Extensible** — add handlers, analytics, admin panel

## Stack

- Python 3.12+ / aiogram 3
- SQLite (aiosqlite)
- APScheduler
- Deploy: Railway.app / Docker / any VPS

## Install

```bash
claude plugin add darobots/telegram-funnel-bot
```

## Usage

In Claude Code:

```
> Create a Telegram funnel bot from these messages: [paste your 4 funnel messages]
```

Or after running `/direct-funnel`:

```
> Now create a Telegram bot from this funnel
```

## License

MIT
