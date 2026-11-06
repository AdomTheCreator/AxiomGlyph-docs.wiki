# Outgoing text localization

Use `{{loc:group.key}}` in the configurable text sent by another plugin. AxiomGlyph resolves the key using the receiving player's language and the language YAML fallback. It is not machine translation. PlaceholderAPI syntax still requires the producing plugin to parse PlaceholderAPI itself.

You can translate the following text:

| Surface | Fields |
| --- | --- |
| System chat | Message component, including the overlay flag already supplied by the sender |
| Actionbar | Dedicated actionbar component |
| Titles | Title and subtitle |
| Bossbar | Title on creation and title updates; health, style and flags are unchanged |
| Inventory menu | Window title |
| Item stacks | Custom name, item name and individual lore lines |
| Signed books | Title, author and pages, including filtered variants |
| Signs and hanging signs | Text on both sides |

Translated item names and descriptions are shown to each player in their
selected language. Other item properties, such as enchantments, attributes and
custom model data, remain unchanged.

## Marker formatting

Markers work even when the source message uses different colors or styles.
Surrounding text keeps its formatting and interactions. Colors defined in a
translation take precedence over the source color. Arguments can contain
balanced braces and other translation keys; see [Placeholders](Placeholders).

## Examples

```yaml
messages:
  menus:
    fishing: '<aqua>Fishing shop'
  items:
    rod-name: '<gold>River rod'
    rod-description: '<gray>A light fishing rod.'
  books:
    welcome-page: '<gold>Welcome!</gold><newline><gray>Explore the world at your pace.'
  signs:
    market: '<blue>Market'
```

Use `{{loc:menus.fishing}}` for a menu title, `{{loc:items.rod-name}}` for an item name, `{{loc:items.rod-description}}` in a lore line, `{{loc:books.welcome-page}}` in a signed book page, and `{{loc:signs.market}}` on a sign line. The key and group remain editable through language YAML files or the web editor. Arguments such as `{{loc:key|value}}` remain supported.

## Current limitations

- Check [Compatibility](Compatibility) for the server versions currently checked.
  Support for a platform does not guarantee every plugin or message format.
- Changes apply the next time the affected content is shown. Reopen menus or
  resend messages after changing language or editing a translation. Existing
  signs, bossbars and item displays may also need to be shown again.
- Menu and inventory item names, lore and signed-book text are translated in
  Survival and Creative. Changing game mode does not disable these translations.
  This includes cursor items, updates to individual slots, equipment and
  item-entity displays. Creative has the same translation coverage as Survival.
- Signed books are supported. Editable book pages remain unchanged. Translated
  signed-book titles follow Minecraft's 32-character title limit.
- Keep translation keys in the original plugin configuration. Editing a sign
  directly in game may replace the key with the text you enter.
- Unknown keys stay visible. Unsupported or invalid content remains unchanged;
  check the server log if a message cannot be translated.

You do not need to reset language files, player preferences or worlds to use
these features.
