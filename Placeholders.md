# Placeholders and language files

## AxiomGlyph format

`{{loc:key}}` reads `messages.key` in the player's selected language.
Use `{{loc:group.key}}` for a nested key. PacketEvents must be installed for
supported outgoing player text. Explicit keys in console logs use the separately
configured console language. See [text coverage](Text-Coverage) for the exact
surfaces and limitations; a key is not resolved in every arbitrary plugin field.

```yaml
messages:
  death:
    kill: "<white>{1}</white> defeated <white>{2}</white>."
  welcome: "<green>Welcome to the server!"
```

In another plugin's configurable message, use:

```yaml
messages:
  killed-player: "{{loc:death.kill|%attacker%|%victim%}}"
  welcome: "{{loc:welcome}}"
```

The other plugin must resolve its own `%attacker%` and `%victim%` tokens before
sending the message. Values separated by `|` become `{1}`, `{2}`, and so on.
Arguments are treated as plain text, with MiniMessage tags escaped.

Escape a literal separator as `\|` and a literal backslash as `\\` in the
placeholder text. YAML has its own escaping rules; single-quoted YAML strings
preserve backslashes as written.

## Colors and formatting

Markers still work when the other plugin applies different colors or styles
to parts of the message. Surrounding text keeps its formatting, hover text,
click actions and insertion text. Colors set in a translation take precedence
over the marker's original color.

## Braces and nested arguments

Balanced single braces are allowed in arguments. For example,

`{{loc:calendar.notice|{MONDAY}}}`

passes the literal text `{MONDAY}` as `{1}`. The same applies to names such
as `{FORTUNA}`. Literal pipes and backslashes still need the escapes described
above.

In supported player messages, you can use a translation key inside another
key's argument. This is useful for help entries that include translated command
argument names:

`{{loc:help.entry|time day {{loc:arguments.world}}}}`

With these language entries:

```yaml
messages:
  help:
    entry: '<gray>Command: <gold>{1}</gold></gray>'
  arguments:
    world: '{world}'
```

the visible text is `Command: time day {world}`.

Arguments are plain text. Put the colors and formatting you want in the
enclosing translation. An argument containing `{2}` stays literal; it is not
treated as another argument to fill. Unknown outer keys remain visible, and
unknown keys inside an argument stay as written.

Use this nested syntax in supported player messages. PlaceholderAPI does not
accept positional arguments; use simple keys for console messages.

## PlaceholderAPI format

Plugins that process PlaceholderAPI placeholders can use:

| Placeholder | Value |
| --- | --- |
| `%axiomglyph_welcome%` | Translation for `messages.welcome` |
| `%axiomglyph_death.kill%` | Translation for a dotted key |
| `%axiomglyph_language%` | Selected language ID |
| `%axiomglyph_language_name%` | Language display name |

This syntax does not accept positional arguments. Tab lists and scoreboards
work through the other plugin's PlaceholderAPI integration. Requests without
a player use the configured console language.

## Files and fallbacks

Language IDs come from filenames such as `languages/en_US.yml`. Set
`default-language` in `config.yml`. Each language file can set a `display-name`
and a `fallback` pointing to another configured language ID. Missing values use
the fallback chain and the configured default. Group names map to the first
key segment; [Groups](Groups) explains the reserved `general` group.

Files remain editable directly. After changing them, run `/ag language reload`
or use **Reload files** in the editor.

## Console

```yaml
console:
  enabled: true
  language: en_US
```

Set `console.language` to the language ID you want for console messages.
Recognized `{{loc:key|argument}}` and `%axiomglyph_key%` placeholders use this
language, including supported startup messages from other plugins. Console
output is plain text. Unknown keys stay visible, and ordinary log messages and
error reports are not automatically translated. Messages shown before AxiomGlyph
loads cannot be translated.

Run `/ag language reload` after changing console configuration. Translation
changes saved in the editor also apply to subsequent console messages.
