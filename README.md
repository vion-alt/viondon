# vion's bot - Telegram-controlled Discord bot

Control a Discord account from Telegram. Log in by sending your Discord user token to the bot. The account stays hosted across restarts.

Telegram ID and bot token are in `config.py` (env vars `OWNER_ID` / `BOT_TOKEN` override them).

## Install

The bot needs `discord.py-self` — the fork that accepts user tokens. Plain `discord.py` and the abandoned
`discord` package share the same import name and will break it (`module 'discord' has no attribute 'Intents'`).
Always install through `setup.sh` so the wrong one is removed first:

## Media and friends commands

`!tts`, `!song`, `!ai`, `!pfp`, `!follow` (friend request) and `!unfollow` (slowly removes friends) work like on the Instagram bot.
`!ai` needs a free `GEMINI_API_KEY` or `GROQ_API_KEY`. Audio files over 9 MB are refused (`FILE_LIMIT`). YouTube may need a
`cookies.txt` next to `main.py` or `SONG_COOKIES` / `SONG_PROXY`. Autobeef commands need `beef.py` and `beef_lines.txt`.

## Status (playing / listening / watching)

`!playing Valorant`, `!listening Spotify`, `!watching YouTube`, `!streaming <name>`, `!competing <name>` set the activity shown on the
hosted account. Different kinds run together (`!playing` plus `!listening` or `!applemusic`); the same kind replaces its own; `!clearpresence` removes all. `!online`, `!idle`, `!dnd`, `!invisible` change the dot; `!clearpresence` removes it; `!games` lists the famous presets
(pick one by name or by its number inside its kind, e.g. `!playing 1`). From Telegram: `/presence @username playing Valorant`, `/games`.
The status is saved and comes back after a restart.

**Apple Music status:** `!applemusic Blinding Lights` (or `!listening apple music <song>`, or `/presence @user applemusic <song>`) shows
"Listening to Apple Music" with the title, artist, album cover and a moving progress bar. Separate songs with `|` to rotate through them;
each one advances when its length ends. Songs come from Apple's public iTunes search, no key needed.

**Pictures on every status:** `!playing`, `!competing` and `!streaming` look the game up in Discord's own game list and show its icon
plus a running "for X minutes" timer; `!watching` uses the show or film poster; `!listening <artist>` uses album art. If nothing matches,
the status shows as plain text. The timer start is saved, so it keeps counting after a restart.

## Quests

`!autoquest` (or `/autoquest @username`) lists the account's open Discord Quests and runs them one by one (it enrolls in each first, and keeps watching for new quests every 30 min until stopped): video quests report watch
progress, play quests send game heartbeats for the quest's length. It posts a line when each starts and finishes; `-autoquest` or
`/stopquest` stops it. Rewards are never claimed by the bot: press Claim on the Quests page. Quests run on their own connection (separate thread, HTTP session and rate limits), so they do not slow commands or the status. Quests that need streaming or a voice
activity are listed as skipped. Discord has no public API for quests, so this uses the same calls the client makes and can break when
Discord changes them.

## Running a command in another chat

`!chats` lists your group chats and DMs with a number each. `!gc <number|channel id|name> !command` runs that command there from
anywhere, e.g. `!gc 2 !autobeef @user`. Commands from the account or an admin are started the moment they arrive, before anything
else is done with the message, so a busy server cannot make them wait.

## Proxies

Set `PROXY=http://user:pass@host:port` for every account, or create `proxies.txt` (one proxy URL per line). Each account is given one
line and keeps it. Empty means a direct connection.

## If the bot stops answering in Telegram

Telegram commands each run in their own thread and hosted accounts are restored in the background, so a slow Discord login or a slow
command can no longer hold up `/menu`. Quest retries stop after 3 tries.
