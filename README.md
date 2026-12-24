# Discord slash commands

An early Node.js experiment from December 2020, made soon after Discord introduced slash commands. It is kept for
history. It is not maintained and is not running anywhere.

It registers commands with Discord's HTTP API and answers them from an Express server:

| Command | What it returned |
| --- | --- |
| `/cat`, `/dog` | A random picture |
| `/pokemon` | Facts about a Pokémon |
| `/docs` | A search of the Discord.js documentation |

Commands live in `commands/`. `structures/` holds the small base class and the reply helper.

The Discord API version and packages it used are out of date, so please read it rather than run it.
