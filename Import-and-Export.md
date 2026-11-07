# Import and export

Open Import / export in an administrator web-editor session. Translator sessions
cannot use this feature.

## Export

Choose a configured language and All groups or a particular group, then select
Download YAML. Export does not modify server files. Its translations keep their
full keys and include explicit values for that language only.

## Import

Upload a YAML file up to 60 KB or paste up to 60,000 characters. Use this format:

```yaml
axiomglyph-format: 1
language: en_US
messages:
  shop:
    welcome: "<green>Welcome, {1}!"
```

Add the file's language through Languages before importing. Choose Keep existing
translations or Overwrite existing translations, then Preview changes. The preview
lists added, replaced and skipped keys without saving. Import translations shows
the plan again and requires confirmation. A backup is kept when changes are saved.

Unlisted keys, other languages, language names and fallback settings are kept.
Duplicate or invalid keys, non-text values, unsupported file formats and conflicts
with parent keys are rejected. Save or discard an open translation draft first.
Check MiniMessage appearance and arguments with Preview after importing.

Files can still be edited directly in languages/<language-id>.yml. Normal language
files use messages and their usual settings; the transfer metadata belongs only
to import/export files. Use /ag language reload after manual edits.

The feature belongs to the server editor. The Velocity preview and receiving
backends do not provide this editor.
