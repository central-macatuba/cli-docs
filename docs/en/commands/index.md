# Command reference

The CLI uses the following command shape:

```text
cm <group> <resource> <action> [arguments] [options]
```

The full executable is `centralmacatuba`; `cm` is its short alias.

## Command groups in the documented implementation

- `api`: Central Macatuba API endpoints and services.
- `id`: CM ID authentication and sessions.
- `language`: interface language.
- `config`: local configuration, profile listing, and validation.
- `doctor`: local diagnostics and safe creation of missing configuration.
- `integrations`: local inventory of known integrations.
- `status`: aggregated service status.
- `host`: public HOST checks.
- `monitor`: WebSocket Monitor and published-document verification.
- `mcraft`: Network, Maps, Mods, Signal, and P2P.
- `wiki`: public Wiki queries.
- `forum`: public Forum queries.
- `completion`: shell completion generation.
- `update` and `self-update`: update checks and installation.
- `version`: installed version.

## Verbs and actions

The CLI uses domain-specific actions such as `status`, `list`, `get`, `search`, `verify`, `validate`, `set`, `login`, `logout`, and `check`. Not every group implements every action. Global `--version` and `-v` options remain available.

## Global options

- `--help`, `-h`: show contextual help.
- `--version`, `-v`: show the version.
- `--json`: request structured output where supported.
- `--profile <name>`: select a profile.
- `--verbose`: enable detailed diagnostics.
- `--debug`: alias of `--verbose` (since 0.1.6); `CM_DEBUG=1` is an alias of `CM_VERBOSE=1`. Sanitized `[cm:debug]` logs on stderr, with no query, body, or credentials — stdout and `--json` stay clean. Debug is not an environment: there is no `CM_ENV` in the CLI; for development, use a named profile (`--profile dev`).
- `--quiet`: reduce non-essential output.
- `--no-color`: disable terminal colors.

Run `cm --help` or `cm <group> --help` to see the exact interface available in your installed version.
