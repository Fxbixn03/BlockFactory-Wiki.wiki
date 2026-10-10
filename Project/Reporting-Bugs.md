Found a bug, a crash or a wrong number on a wiki page? Please report it as an issue in the
[BlockFactory-Wiki repository](https://github.com/Fxbixn03/BlockFactory-Wiki/issues). The mod's source code is
not public, so that repository is the place for all feedback.

## What to include

- **Version** of BlockFactory and of Hytale.
- **Singleplayer or server**, and whether other mods are installed.
- **What you did**, what you expected and what happened instead. Steps to reproduce help most.
- **Logs** (see below), and a screenshot if it is something you can see.
- For a **wrong number on a wiki page**: the page and what the game shows instead.

## Where the logs are

| Log | Where | When it matters |
| --- | --- | --- |
| Client log | `UserData/Logs/<date>_client.log` in your Hytale folder (Windows: `%AppData%\Hytale\UserData\Logs\`) | You were disconnected, textures look pink or missing, the game crashed |
| Server log | `logs/<date>_server.log` in the server folder; in singleplayer `UserData/Saves/<world>/logs/` in your Hytale folder | Machines, research, enemies or saving behave wrongly |

BlockFactory writes what it does to the server log in English: research completed, attacks, saving, errors. Attach
the log of the session in which the problem happened, or at least the lines around it.

## Disconnected while using a window?

If the game drops you when you open or click a BlockFactory window, the client log names the reason in its last
lines. Please attach it; this kind of bug is usually quick to fix once the log is there.

## Security issues

Please don't post security problems in a public issue. See
[SECURITY.md](https://github.com/Fxbixn03/BlockFactory-Wiki/blob/main/SECURITY.md).
