# AntCord Discord Bot

A legacy Python Discord bot for moderation, member tracking, search, text-to-speech, and Genshin Impact information.

> **Project status:** AntCord uses Discord.py 1.7.3 and Python 3.10.1. The source contains hard-coded credential placeholders and server-specific IDs, so review and update the configuration before running it.

## Features

- Anime and manga lookup
- Google search results
- Genshin Impact player statistics
- Text-to-speech in Discord voice channels
- Welcome voice announcements
- Role assignment and synchronization
- Birthday tracking and announcements
- Profanity filtering and warning counts
- Scammer-link restrictions
- Server moderation commands
- TinyDB-backed JSON storage

## Requirements

- Python 3.10.1
- A Discord bot token
- FFmpeg available on `PATH`
- Required Discord permissions and intents
- The packages listed in `requirements.txt`

## Installation

```bash
git clone https://github.com/thewhiteant/Discord_Bot_AntCord.git
cd Discord_Bot_AntCord
python -m venv .venv
```

Activate the environment:

```bash
# Linux/macOS
source .venv/bin/activate

# Windows
.venv\Scripts\activate
```

Install dependencies:

```bash
python -m pip install -r requirements.txt
```

## Configuration

Before starting the bot:

1. Replace `#Token` in `whiteant.py` with a Discord bot token.
2. Replace the Genshin credential placeholder in `gsk.set_cookie(...)` if using `x.gen`.
3. Review server-specific channel, role, member, and nickname references.
4. Enable the required Discord intents and permissions.

Do not commit tokens or cookies. Move credentials to environment variables or a secure secret manager when modernizing the bot.

## Running the Bot

```bash
python whiteant.py
```

The Heroku-style `Procfile` uses:

```text
worker: python whiteant.py
```

## Commands

The command prefix is `x.`.

| Command | Description |
| --- | --- |
| `x.help` | Display the command help embed |
| `x.mangatx <name>` | Search MangaTX |
| `x.anime <name>` | Search MyAnimeList anime details |
| `x.gs <query>` | Search Google |
| `x.gen <UID>` | Display Genshin Impact statistics |
| `x.gv <Facebook URL>` | Facebook video command |
| `x.t <text>` | Play text-to-speech in a voice channel |
| `x.tgs <text>` | Send a text-to-speech message |
| `x.addgali <word>` | Add a filtered word; requires `Whiteant` |
| `x.delt <count>` | Delete recent messages; requires `Whiteant` |
| `x.rl <role>` | Add a role to the command user; requires `Whiteant` |
| `x.rerl <role>` | Remove a role from the command user; requires `Whiteant` |
| `x.dm <user> <message>` | Send a private message; requires `Whiteant` |
| `x.leavex` | Leave the current guild; requires `Whiteant` |
| `x.addbd <member> <YYYY-MM-DD>` | Store a birthday; requires `Jucy` |
| `x.scammer <member>` | Mark a member as a scammer; requires `Whiteant` |
| `x.showdata <member>` | Display stored member data; requires `Whiteant` |
| `x.showidata <member ID>` | Display member data by Discord ID; requires `Whiteant` |
| `x.alladd` | Add missing members to local JSON data |
| `x.allrl` | Synchronize supported roles into local JSON data |

## Data Files

- `maindb.json` — member IDs, birthdays, warning counts, scammer status, and roles
- `Galidb.json` — filtered words

Back up these files before replacing or resetting the bot's workspace.

## Project Structure

```text
.
├── whiteant.py       # Bot commands and event handlers
├── maindb.json       # Member data
├── Galidb.json       # Profanity filter data
├── requirements.txt  # Python dependencies
├── Procfile          # Worker deployment configuration
└── runtime.txt       # Python runtime declaration
```

## Security

This repository is not ready for deployment as-is. Replace placeholders, restrict bot permissions, keep secrets out of source control, and rotate any credentials that may already have been exposed.

## License

No license is specified. All rights are reserved unless the repository owner provides an explicit license.
