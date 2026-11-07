# Platforms and networks

AxiomGlyph has a server edition and a separate experimental Velocity preview.
Choose the edition for the platform where you will install it.

| Platform | Current status |
| --- | --- |
| Paper, Purpur, Folia | Existing server edition; see [Compatibility](Compatibility) for checked builds |
| Bukkit / CraftBukkit / Spigot | Compatibility is not yet confirmed |
| Velocity | Experimental separate preview; use a checked combination below |
| BungeeCord | Planned; no working edition is available yet |
| Waterfall | Not supported; upstream is no longer maintained |

## Standalone server

Use the existing server edition on a supported Paper-family server. This is
the edition described in the web editor, PlaceholderAPI and console guides.

## Velocity network preview

The preview keeps language files and player language choices on the proxy.
Backend plugin messages still need explicit `{{loc:key}}` placeholders. Put
the matching translations in the proxy's language files. Text without a
translation key is not automatically translated.

The preview targets the same player-text features as the server edition,
including menus and item text in Creative. Local checks have covered two connected backends, independent player languages,
server switching, reconnect and Creative inventory use. Broader game-client
verification remains open; this is still a preview.

For an isolated evaluation, use the separate AxiomGlyph Velocity jar with
**PacketEvents for Velocity 2.14.0** on the proxy. Do not put the Velocity jar
in a Bukkit/Paper server. Use Java 25 for the currently checked setup.

Configure `default-language` and `detect-client-language` in the proxy plugin's
`config.yml`. Add or edit its `languages/<language-id>.yml` files using the
existing `messages:` format. Groups remain part of dotted keys, such as
`menus.shop.title`.

| Command | Purpose | Permission |
| --- | --- | --- |
| `/ag language` | View the selected language and clickable language choices | Available to players |
| `/ag language <id>` | Save a manual language choice | Available to players |
| `/ag language reset` | Return to client-language detection or the default | Available to players |
| `/ag language reload` | Reload proxy language files | `axiomglyph.reload` |
| `/ag preview <key> [arguments]` | Preview a translation in game | `axiomglyph.preview` |

Use `/axiomglyph` if another proxy plugin already owns `/ag`.

Use one active packet-translation edition per connection. For backend
PlaceholderAPI and console integrations, an optional experimental receiving mode
is now available: see [Network synchronization](Network-Synchronization).
It disables backend packet translation while receiving catalogs from Velocity.

## Checked network combinations

With PacketEvents for Velocity **2.14.0**:

| Proxy | Minecraft clients and Paper backends | Status |
| --- | --- | --- |
| Velocity 4.3.0 build 44 | 1.21.11, Paper build 132 | Checked locally with two backends |
| Velocity 3.4.0-SNAPSHOT build 563 | 1.21, Paper build 130 | Checked locally with two backends |
| Velocity 4.3.0 build 44 | 1.21 | Not compatible with the current dependency combination |

Choose a checked combination for evaluation. A newer proxy does not guarantee
compatibility with every older client. Minecraft 26.3 network traffic and a full
official-client review are not covered by these results.

## Features still limited to the server edition

- Web editor and editor backup management.
- PlaceholderAPI integration, including tabs and scoreboards that rely on it.
- Console localization on each backend server.

The proxy preview does not synchronize catalogs with backend installations.
Its language selector is a chat list rather than an inventory menu. Already
visible content may need to be shown again after a language change.

No source or jar download is offered through this Wiki. Preview builds remain
private. BungeeCord and broader Bukkit/Spigot support will be documented when
they are ready for evaluation.

Waterfall status: [official PaperMC notice](https://papermc.io/downloads/waterfall/).
