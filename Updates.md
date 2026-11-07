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

- Translate markers correctly in messages that use mixed colors and styles,
  preserving surrounding formatting and interactions.
- Accept balanced single braces in arguments, including `{FORTUNA}` and
  `{MONDAY}`, with escaped separators and backslashes.
- Support translation keys inside player-message arguments, including
  NightCore help entries.
- Retain Creative and unknown-game-mode item guards. Existing language files
  and configuration do not need to be reset.

No new settings or language-file reset are required. These improvements do
not change the listed [compatibility limits](Compatibility). No jar or source
download is provided through this Wiki.

## Creative menu support — latest private 1.0.0 build

Menu and inventory item names, lore and signed-book text remain translated in
Survival and Creative. Switching between these modes no longer disables those
translations. Original item properties are preserved during supported inventory
interactions.

Stop the server, replace the supplied jar and restart. Reopen any existing
menus. No new configuration settings or language-file reset are required.

### Same coverage in Survival and Creative

The latest supplied build also translates equipment and item-entity displays
in Creative. All supported translation features now have the same coverage
in Survival and Creative, including after changing mode.

Restart after installing the update. Already visible content may need to be
shown again. Editable book pages remain unchanged in both modes; signed books
are supported.

## Velocity preview evaluation

The separate Velocity preview has been checked locally with two backends,
individual player languages, server switching, reconnect and Creative items.
Use the specific [checked combinations](Platforms-and-Networks) rather than
assuming every proxy/client version is supported. Velocity 4.3.0 with 1.21
clients is not compatible with the current dependency combination.

The latest private test build also improves colored sign translations. Existing
language files do not need to be reset. No operational server update or public
jar download is performed by publishing this documentation.

## Editor and diagnostics — current private 1.0.0 build

- Use /ag doctor for a YAML problem report, or a clean-result message.
- Preview unsaved translations and sample arguments in the editor; use
  /ag preview <language> <key> [arguments...] for a loaded key in game.
- Review warnings before saving and reload data when another edit conflicts.
- Import/export YAML translations by language or group with a change preview.
- Give translators access to selected languages and groups using the new grants.
- Evaluate optional receiving backends for centrally managed Velocity translations.

See [Diagnostics](Diagnostics), [Web editor](Web-Editor),
[Import and export](Import-and-Export), [Permissions](Permissions) and
[Network synchronization](Network-Synchronization).

Existing configuration and translation files can be kept. Network mode is opt-in
and remains experimental; no environment variables are enabled automatically.
Restart after replacing the jar. Generate a new editor link and refresh the page
to load the updated interface. No public binary or source download is provided.
