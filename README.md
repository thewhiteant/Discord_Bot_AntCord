# AntCord Discord Bot

AntCord is a Python Discord bot with commands for search, moderation, role management, text-to-speech, birthday tracking, Genshin Impact statistics, and anime/manga lookup.

> **Project status:** This repository is a legacy project based on Discord.py 1.7.3 and Python 3.10.1. It contains hard-coded secrets/placeholders and should be reviewed before deployment.

## Features

- Anime and manga search
- Google search result embeds
- Genshin Impact player statistics
- Text-to-speech in Discord voice channels
- Welcome voice announcements
- Member role synchronization and management
- Birthday tracking and announcements
- Profanity filtering and warning counters
- Scammer-link restrictions
- Discord server moderation commands
- TinyDB-backed JSON storage

## Requirements

- Python 3.10.1
- Discord bot token
- FFmpeg available in `PATH` for voice playback
- A Discord server and the required permissions/intents
- Genshin Impact cookie/token data for `genshinstats`, if using `x.gen`

Dependencies are listed in `requirements.txt`.

## Installation

1. Clone the repository:

```bash
git clone https://github.com/thewhiteant/Discord_Bot_AntCord.git
cd Discord_Bot_AntCord
```

2. Create and activate a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

On Windows:

```powershell
python -m venv .venv
.venv\Scripts\activate
```

3. Install dependencies:

```bash
python -m pip install -r requirements.txt
```

4. Configure the bot:

- Replace `#Token` in `whiteant.py` with your Discord bot token.
- Replace the Genshin placeholder in `gsk.set_cookie(...)` with valid credentials.
- Review server-specific IDs, role names, nicknames, and channel IDs before running the bot.

## Running Locally

```bash
python whiteant.py
```

The Heroku-style `Procfile` starts the bot with:

```bash
python whiteant.py
```

## Discord Setup

In the [Discord Developer Portal](https://discord.com/developers/applications):

1. Create an application and add a bot.
2. Copy the bot token into the configuration.
3. Enable the required privileged intents, especially **Server Members Intent** and **Message Content Intent**.
4. Invite the bot to a server with permissions for messages, embeds, roles, member management, voice channels, and message deletion.

## Commands

Prefix: `x.`

| Command | Description |
| --- | --- |
| `x.help` | Display the available command list |
| `x.mangatx <name>` | Search MangaTX for a manga |
| `x.anime <name>` | Search and display anime details |
| `x.gs <query>` | Return Google search links |
| `x.gen <UID>` | Display Genshin Impact statistics |
| `x.gv <Facebook URL>` | Facebook video-related command |
| `x.t <text>` | Convert text to speech in a voice channel |
| `x.tgs <text>` | Send a text-to-speech message |
| `x.addgali <word>` | Add a filtered word (requires `Whiteant`) |
| `x.delt <count>` | Delete recent messages (requires `Whiteant`) |
| `x.rl <role>` | Assign a role (requires `Whiteant`) |
| `x.rerl <role>` | Remove a role (requires `Whiteant`) |
| `x.dm <user> <message>` | Send a private message (requires `Whiteant`) |
| `x.leavex` | Make the bot leave the current guild (requires `Whiteant`) |
| `x.addbd <member> <YYYY-MM-DD>` | Store a member birthday (requires `Jucy`) |
| `x.scammer <member>` | Mark a member as a scammer (requires `Whiteant`) |
| `x.showdata <member>` | Show stored member data (requires `Whiteant`) |
| `x.showidata <member ID>` | Show member data by Discord ID (requires `Whiteant`) |
| `x.alladd` | Add missing members to local JSON data |
| `x.allrl` | Synchronize supported roles into local JSON data |

## Data Files

- `maindb.json` — member IDs, birthdays, warning counts, scammer status, and roles
- `Galidb.json` — filtered words

Keep these files when redeploying or back them up before resetting the bot's workspace.

## Security

Do not commit tokens, cookies, or private credentials. Replace `#Token` and `#genshin token` before running, preferably by moving them into environment variables and loading them with `python-dotenv`.

If credentials were previously committed or exposed, revoke and rotate them immediately.

## License

No license has been specified for this repository. All rights are reserved unless the repository owner provides an explicit license.
