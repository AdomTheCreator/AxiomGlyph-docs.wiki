# Compatibility

Current private version: **1.0.0**. AxiomGlyph targets Minecraft **1.21.x–26.x**
on Paper, Purpur and Folia. Use a compatible Java version and dependency builds
for your chosen Minecraft server.

## Checked server builds

The following combinations were checked locally on **2026-11-05**, with
PacketEvents **2.14.0** and PlaceholderAPI **2.12.3**:

| Platform | Minecraft | Build | Java | Core features | Player-facing translation coverage |
| --- | --- | --- | --- | --- | --- |
| Paper | 1.21 | 130 | 21 | Checked | Checked; full in-game review remains open |
| Paper | 1.21.11 | 132 | 21 | Checked | Checked; full in-game review remains open |
| Paper | 26.1.2 | 74 | 25 | Checked | Checked; full in-game review remains open |
| Paper | 26.3 | 242 | 25 | Checked | Incomplete |
| Folia | 1.21.11 | 14 | 21 | Checked | Checked; full in-game review remains open |
| Folia | 26.3 | 6 (Alpha) | 25 | Checked | Incomplete |
| Purpur | 1.21.11 | 2568 | 21 | Checked | Checked; full in-game review remains open |
| Purpur | 26.3 | 2655 | 25 | Checked | Incomplete |

Core features include startup, commands, the web editor, translation saves,
backups and restore, console language selection, and normal shutdown.
Player-facing coverage includes individual language choices, chat, actionbars,
titles, bossbars, menu titles, item names and lore, signed books and sign text.
The Folia 1.21.11 checks also included players in different regions and the
language selector.

Folia 26.3 build 6 is an upstream **Alpha** release. It should not be treated as
a stable production build merely because AxiomGlyph starts successfully.

## Latest private build

The 2026-11-06 update improves console translation during startup and marker
handling in styled messages and help entries. No additional settings or a
language-file reset are required. See [Updates](Updates) for installation steps.

## Before using a build on your server

- The table lists specific builds; it does not certify every release in these
  version ranges or every combination of other plugins.
- Full in-game coverage on Minecraft 26.3 remains incomplete.
- Check the text surfaces you rely on, particularly signs, books and equipment,
  before using a new server build in production.
- The latest private build adds menu and inventory translations in Creative.
  Full in-game review of this update remains open. Creative now has the same translation coverage as Survival, including
  equipment and item-entity displays. Editable book pages remain unchanged
  in both modes.
- Language changes do not automatically refresh all existing visible text.
- No performance percentage or long-running load guarantee is claimed.
- Remote editor access also depends on your own HTTPS, firewall and hosting
  configuration.

See [Text coverage](Text-Coverage) for feature limits and
[Languages and backups](Languages-and-Backups) for language management and
recovery.

## Proxy edition

The table above describes the server edition. See [Platforms and networks](Platforms-and-Networks) for the separate experimental Velocity edition, its checked network combinations and exclusions.
