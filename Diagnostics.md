# Diagnostics

Run /ag doctor in game, or ag doctor in the server console. It requires
axiomglyph.doctor (operators by default).

If errors or warnings are found, the command reports the location of
plugins/AxiomGlyph/diagnostics/doctor.yml. Open this YAML file for its timestamp,
totals and complete list of findings. The command does not list findings in chat.

It checks YAML syntax and duplicate keys, default and console languages, missing
fallback targets, fallback cycles, missing or empty translations, non-text values,
and integration availability. Missing local keys supplied by fallback and optional
integrations are warnings, not necessarily faults. Quote numeric translation text.

When no problems are found, the command says No problems found and removes an
obsolete generated report. Each report replaces the previous one; copy it first
if you need its history. Configuration and translation files are not modified.

Checks run at most once every ten seconds. Results describe current disk files,
which can differ from loaded translations. After correcting files, use
/ag language reload. The command compares keys present in the language catalog;
it cannot discover keys used only in another plugin's configuration.

This command is available in the server edition, not the Velocity preview.
