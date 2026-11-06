# Updates and rollback

No public plugin release or automatic update service is available yet. Updates
are supplied manually to authorized development installations.

1. Read the supplied change notes and tested compatibility information.
2. Stop the server normally and back up the plugin data directory and old jar.
3. Replace only the AxiomGlyph jar. Keep language files, groups.yml, config.yml
   and players.yml. Never run two versions simultaneously.
4. Add any newly documented settings, then start the server and inspect the log.
5. If an update fails, stop the server and restore both the old jar and its
   matching data backup. Avoid plugin hot-reload tools.

Missing new configuration options use built-in defaults. Existing configuration
files are not replaced automatically. See [Languages and backups](Languages-and-Backups)
for editor restore, retention and the scope of a catalog backup.

## Private 1.0.0 marker fixes — 2026-11-06

- Resolve outgoing markers split across adjacent text components with different
  colors and styles, preserving surrounding formatting and interactions.
- Accept balanced single braces in arguments, including `{FORTUNA}` and
  `{MONDAY}`, with escaped separators and backslashes.
- Resolve nested argument markers in outgoing Adventure text, including
  NightCore help entries, without reparsing marker text introduced by a
  translated value.
- Retain Creative and unknown-game-mode item guards. Existing language files
  and configuration do not need to be reset.

Verification: Java 21 target compilation, 60 styled-marker assertions, nested
help/hover and escaping checks, console and concurrency regressions, and
simulated 26.3 item-name/lore serialization, chat/title and Creative-guard tests
passed. These checks do not extend the published live-server compatibility
matrix or certify all third-party plugin versions. No jar or source download
is published with this documentation update.
