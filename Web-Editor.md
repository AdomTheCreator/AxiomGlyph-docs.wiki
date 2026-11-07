# Web editor

## Open a session

Run `/ag editor` with `axiomglyph.editor` permission (operators by default), or
with the restricted translator grants described in [Permissions](Permissions).
Open the generated link. It grants editing access for 30 minutes and is invalid
after a server restart. Do not share session links or include them in screenshots
and bug reports. Opening the base address alone does not authorize API access.

The editor binds to `127.0.0.1:8765` by default. Open the link on the computer
running the Minecraft server. To connect from elsewhere, follow
[External editor access](Remote-Editor). Editor network changes require a restart.

## Edit translations

Search or filter by group, then open a translation. Select a group, enter the
placeholder key and fill in one field per configured language. Leave a language
field empty to use its fallback. **Save** writes the actual YAML files on the
server and displays the AxiomGlyph and PlaceholderAPI formats for that key.

Right-click a row to delete it without opening it. Deletion requires confirmation.
Use the theme control to switch between light and dark mode; the preference is
kept in the browser.

## Manage the catalog

- **Groups** creates or deletes groups. Removing a group also removes its
  translations. The reserved `general` group is protected.
- **Languages** adds a language with a name and fallback, or removes an existing
  one. The default language is protected. Removed languages are backed up and
  fallback references and affected player preferences are remapped.
- **Backups** restores the language and group catalog from before an editor
  change. A recovery copy of the current catalog is created first. Read
  [Maintenance](Languages-and-Backups) before restoring.
- **Reload files** reads translations edited directly in YAML. Main configuration
  changes should use `/ag language reload`.

## Save and exit

**Save and exit** saves an open draft, verifies active language files on the
server, and revokes the session only after successful verification. A validation,
network or disk error keeps the interface available so you can recover your work.
Closing the browser tab does not save an unfinished draft.

Keep backups for recovery after a process crash or machine failure. Server
backups are not an off-site copy of the data.

## Checks before saving

Invalid placeholder names and malformed translation markers block Save and
Save and exit. Empty language fields and different argument sets show a warning;
you can continue when intentional, including when relying on fallback text.
Duplicate destination keys are rejected.

## Preview

Each language field has a Preview button for its unsaved text. Enter sample
arguments as one name=value per line, for example 1=Diamond or player=Alex.
Preview does not save. Browser fonts, obfuscation, interactions and game-specific
components can differ from Minecraft. Use /ag preview <language> <key> [arguments...]
in game to check a loaded key. See [Commands](Commands-and-Permissions).

## Concurrent changes

If another editor saves, or files change externally, a stale save is refused.
Your draft remains open. Copy text you want to keep, use Reload files, and reopen
the translation before applying your changes. Reload files asks before discarding
an open draft. Translator sessions need an administrator to reload external edits.
There is no automatic merge or forced overwrite. Avoid editing files during a save.

## Import and export

Administrators can open Import / export in the sidebar and download a YAML file
for one language, optionally filtered to one group. The export contains that
language's explicit translations, not fallback text. See [Import and export](Import-and-Export).

## Restricted translators

Translator sessions display only assigned languages and groups. They can edit
existing translation text but cannot create, rename or delete keys, manage
languages or groups, restore backups, import/export or reload files.
See [Permissions](Permissions) for setup and session lifetime.
