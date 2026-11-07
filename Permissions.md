# Permissions

AxiomGlyph uses the following permission nodes. Assign them through your server's
permissions manager, such as LuckPerms.

| Permission | Default | Allows |
| --- | --- | --- |
| `axiomglyph.use` | All players | Open `/ag language` and change your own language with `/ag language <code>` |
| `axiomglyph.others` | Operators | Set another online player's language with `/ag language <player> <code>` |
| `axiomglyph.reload` | Operators | Reload configuration and translations with `/ag language reload` |
| `axiomglyph.translate` | Nobody | Open a restricted translator session with `/ag editor`; requires language and group grants |
| `axiomglyph.translate.language.<id>` | Explicit grant | Allow one configured language in a translator session |
| `axiomglyph.translate.group.<group>` | Explicit grant | Allow one configured group in a translator session |
| `axiomglyph.editor` | Operators | Generate a web editor session with `/ag editor` |
| `axiomglyph.preview` | Operators | Preview a key with `/ag preview <language> <key> [arguments...]` |
| `axiomglyph.doctor` | Operators | Run read-only diagnostics with `/ag doctor` |

**All players** means the node defaults to `true`. **Operators** means it
defaults to `op`. Explicit assignments from a permissions manager can change
the effective result. AxiomGlyph does not change group membership or grant OP.

Receiving translated messages and detecting the client language require no
additional permission. `axiomglyph.use` controls opening the selector and
manually choosing a language.

## Assign permissions with LuckPerms

These examples use an existing `default` or `admin` group. Replace group and
player names with those on your server. In the server console, omit the leading
slash. Running LuckPerms commands requires the appropriate LuckPerms permissions.

### Let players choose their language

This is already enabled by AxiomGlyph's default, but can be assigned explicitly:

```text
/lp group default permission set axiomglyph.use true
```

### Allow an administrator to manage AxiomGlyph

```text
/lp group admin permission set axiomglyph.use true
/lp group admin permission set axiomglyph.others true
/lp group admin permission set axiomglyph.reload true
/lp group admin permission set axiomglyph.editor true
/lp group admin permission set axiomglyph.doctor true
```

The administrative nodes are independent. Giving someone editor access does
not also grant the ability to change another player's language or run the
reload command.

### Give one person access to the editor

```text
/lp user PlayerName permission set axiomglyph.editor true
```

An administrative editor session grants full catalog access. Restricted translator
sessions can edit existing keys only within their assigned languages and groups.
They cannot create, rename or delete keys, manage languages/groups, import/export,
restore backups or reload files.

### Deny manual language selection

```text
/lp user PlayerName permission set axiomglyph.use false
```

To remove that explicit assignment and return to inherited/default behavior:

```text
/lp user PlayerName permission unset axiomglyph.use
```

An explicit `false` and removing an assignment have different meanings. See
[LuckPerms usage](https://luckperms.net/wiki/Usage) and
[permission command reference](https://luckperms.net/wiki/Permission-Commands).

## Editor sessions and permission changes

The editor permission is checked when a session link is generated. The browser
then authenticates with that session token. Removing a player's permission does
not revoke an already issued session.

Keep editor links private. **Save and exit** saves the draft and revokes that
session after verification; sessions also expire after 30 minutes or a server
restart. An administrative session holder can use the editor's reload and catalog operations
without a separate in-game `axiomglyph.reload` check.

## Check a permission problem

Confirm the exact node, the player's inherited groups and any explicit denial
in your permissions manager. Test the actual player account; an operator's
default administrative permissions can differ from a regular player's.
Command aliases use the same checks as the canonical `/ag` commands.

## Restricted translator example

Grant a non-operator access to Italian translations in the sunlight group:

```text
/lp user Translator permission set axiomglyph.translate true
/lp user Translator permission set axiomglyph.translate.language.it_IT true
/lp user Translator permission set axiomglyph.translate.group.sunlight true
```

The player runs `/ag editor`. Grant both at least one language and one group;
use `general` for ungrouped keys. Permissions refer to exact configured IDs.
Do not grant `axiomglyph.editor` to a restricted translator: that node gives full
administrative editor access and takes precedence. Operators receive it by default.

The session captures these grants when its link is created. Later permission
changes apply to newly generated links, not existing sessions; existing links
expire after 30 minutes, Save and exit, or a server restart. Translators must
copy drafts before refreshing after a conflict. External file changes requiring
a catalog reload need an administrator. Only assigned languages and groups are available in the translator session.
