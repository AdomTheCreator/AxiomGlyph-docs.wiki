# Experimental Velocity catalog synchronization

Velocity is the authority for the shared translations and player language choices.
This optional mode requires both the Velocity jar and the server jar on receiving
Paper-family backends. Standalone installations are unchanged when the environment
variables below are absent. This is an experimental integration, not a new claim
of full network or game-version compatibility.

## Proxy

Manage languages in the Velocity plugin's languages/ directory and use
/ag language reload on Velocity. This edition still has no web editor.
Set these environment variables on the proxy process before starting it:

- AXIOMGLYPH_NETWORK_PORT: a dedicated port between 1024 and 65535.
- AXIOMGLYPH_NETWORK_SECRET: a private random shared secret of at least 32 characters.

The catalog endpoint binds to loopback only, at /catalog on that port.
For backends on another machine, expose this endpoint through an HTTPS reverse
proxy with a valid certificate. Keep the endpoint restricted to the receiving
servers where possible. Never put the secret in a URL or commit it to Git.

## Receiving backends

Set these environment variables for each backend process:

- AXIOMGLYPH_NETWORK_URL: the full catalog URL, e.g. http://localhost:9876/catalog
  on the same machine, or https://your-proxy.example/catalog across machines.
- AXIOMGLYPH_NETWORK_SECRET: the same private shared secret.

Remote HTTP, credentials embedded in URLs and redirects are rejected.
Restart after changing these settings. No variables are added automatically.

Receiving mode disables backend outgoing packet translation and web editing.
Velocity owns packet translation; backend PlaceholderAPI and console rendering
use the received catalog. Language selection and reload commands belong on
Velocity. Backend local configuration and translation YAML files are not overwritten.

Backends request a full snapshot every five seconds, including resolved fallback
texts, language names and effective languages for players online on the proxy.
Language changes and proxy reloads therefore reach backend integrations on the
next successful poll. Existing displayed text is not forcibly refreshed.

Run /ag network on Velocity for endpoint status. Run ag network in a backend
console for its last synchronization status. These commands require
axiomglyph.doctor. They never print the secret.

## Limits and recovery

The transport limits snapshots to 8 MB, 128 languages and 100,000 keys per
language; individual translation strings must fit the supported 65 KB transfer limit.
Invalid snapshots are rejected. On failure, the backend retains its previous
in-memory snapshot and reports a failed synchronization. It does not spam logs.
After a backend restart, local catalog data is used until the first successful
synchronization; there is no persistent replica cache yet. Startup console logs
before the first synchronization still use local translations.

Removing the receiver URL and restarting returns a backend to standalone mode.
Backups and generated doctor reports remain local. This mode does not replicate
editor sessions, groups registry, server configuration, backup history or files.
Use Velocity's command syntax from [Platforms and networks](Platforms-and-Networks);
server editor and doctor features are not available on the proxy.

The current mode remains experimental. Use a checked platform combination and
verify your network before enabling it for players.
