# Commands and permissions

This guide covers the server edition. For the experimental Velocity preview, see [Platforms and networks](Platforms-and-Networks).

See [Permissions](Permissions) for defaults, LuckPerms examples and editor access scope.

| Command | Purpose | Permission |
| --- | --- | --- |
| `/ag language` | Open the player language selector | `axiomglyph.use` |
| `/ag language <code>` | Choose your language | `axiomglyph.use` |
| `/ag language <player> <code>` | Set another player's language | `axiomglyph.others` |
| `/ag language reload` | Reload configuration and translations | `axiomglyph.reload` |
| `/ag editor` | Open an administrator or restricted translator session | `axiomglyph.editor` or `axiomglyph.translate` with language/group grants |
| `/ag doctor` | Check language files and write a YAML report when problems are found | `axiomglyph.doctor` |
| `/ag preview <language> <key> [arguments...]` | Preview a loaded translation in game | `axiomglyph.preview` |
| `/ag network` | Show standalone or receiving-backend synchronization status | `axiomglyph.doctor` |

`axiomglyph.use` is granted to players by default. Other permissions default to
operators. Opening a language selector does not require editor permission.

`/axiomglyph` and `/glyph` are aliases of `/ag`. The standalone commands
`/language`, `/lang` and `/lingua` remain for compatibility; use the canonical
`/ag language` form in new configurations and documentation.

An editor link grants editing access for 30 minutes. Treat it as a credential
and use **Save and exit** to end a session after saving.
