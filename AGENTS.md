# lineup2spotify

Read [README.md](README.md) and [SPOTIFY_API_CHANGES.md](SPOTIFY_API_CHANGES.md)
before changing playlist behavior. Preserve PKCE authentication, artist-match
handling, duplicate removal and existing playlist identity.

Do not read, print or commit `.env` or `.spotify_cache`. Use synthetic band
lists and mocked API responses for tests. `run_playlist.sh` installs
dependencies, opens account consent and may change real playlists and local
band files; never run it as a routine validation command.

Use `bash -n extract_bands.sh run_playlist.sh` for shell syntax and focused
offline Python checks for changed code. There is no declared test runner;
do not invent passing tests. A dry run may still access Spotify and is not
an offline test.

Confirm the current repository/worktree and the user's scope. Reviews are
read-only. Preserve unrelated work; account access, playlist writes, commits
and pushes require explicit scope. MCP and global Codex settings stay separate.

## Code Review Rules

AGENTS.md is instruction routing, not permission configuration. Read the
linked repository contract explicitly; VS Code/Copilot-specific tools named
there are not installed Codex tools. These safety boundaries override legacy
automatic execution, broad staging, arbitrary port kills or merge/deploy steps.
Reviews stay read-only. Report concrete behavioral issues and distinguish
missing evidence from verified failures. Preserve unrelated work and secrets.
No commit, push, merge, release, deployment or live-system operation follows
from loading these files. MCP, trust, sandbox and global settings are unchanged.
