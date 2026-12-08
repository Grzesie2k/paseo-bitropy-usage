# paseo-bitropy-usage

> **Archived.** This plugin has moved into [paseo-opencode-usage](https://github.com/Grzesie2k/paseo-opencode-usage), which combines the Bitropy, GitHub Copilot and LiteLLM usage sources in one plugin. Please use that repository instead.

A [Paseo](https://paseo.sh) plugin that shows your Bitropy router budget for OpenCode in the Usage panel.

## What it shows

- The effective monthly budget as a usage window, with the cycle reset time.
- Per-budget spend, remaining amount and limit in USD.

## How it works

- Reads the active OpenCode credential that carries a portal token from the local OpenCode database (`~/.local/share/opencode/opencode.db`, or `$XDG_DATA_HOME/opencode/opencode.db`) using the `sqlite3` CLI in read-only mode.
- Detects the portal from the token's `iss` claim. If the token is not a JWT, it falls back to `OPENCODE_BITROPY_AUTH_PORTAL_URL` or `BITROPY_AUTH_PORTAL_URL`.
- Calls `GET /api/v1/llm-router/me/usage` on that portal.
- Does not refresh tokens: OpenCode owns the refresh, so an expired token shows as unavailable until OpenCode renews it.
- Shows nothing when no matching credential exists.

## Requirements

- Paseo `>= 0.9.2`
- `sqlite3` on `PATH`
- A logged-in OpenCode provider that stores a portal token

## Install

```sh
npm install
paseo plugin install "$PWD"
```

## Develop

```sh
npm run typecheck
paseo plugin reload paseo-bitropy-usage
paseo usage
```

## License

MIT
