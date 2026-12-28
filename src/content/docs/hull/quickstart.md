---
title: Quick start & CLI
description: "Use n24q02m-hull (Python) and @n24q02m/hull (TypeScript) for CLI-first config, token auth, skills digest checks, and MCP HTTP hosting"
---

`hull` provides the shared runtime core for the `n24q02m` MCP stack (`wet`, `crg`, `mnemo`, `telegram`, `email`, `notion`, and `workspace`). Use this guide when building or operating a server on top of `hull_core`, `hull_web`, or `@n24q02m/hull`.

## Install

### Python (`n24q02m-hull`)

```sh
pip install n24q02m-hull               # hull_core only (auth, config, storage, MCP lifecycle)
pip install "n24q02m-hull[web]"        # + hull_web (search, scraping, SSRF guards)
pip install "n24q02m-hull[mteb]"       # + pyarrow for model_selection MTEB fetchers
```

### TypeScript (`@n24q02m/hull`)

```sh
npm install @n24q02m/hull
# or
bun add @n24q02m/hull
```

Both distributions release in lockstep at the same version.

## CLI-first workflow (Python)

From a source checkout (`uv sync`) or any tool embedding the `hull` CLI:

```sh
uv run hull config init                  # write ~/.hull/config.toml (OpenRouter defaults)
uv run hull config set server.port 8771  # update one key in place, keeping comments
uv run hull config get server.port       # read one key (secrets are redacted)

printf '%s' "$TOKEN" | uv run hull token hash  # mint scrypt token_hash from stdin
uv run hull status                       # inspect auth mode, bind address, DB path
uv run hull doctor                       # check Python, config, and users.toml health

uv run hull skills digest ./skills       # pin SHA-256 digests for skill files
uv run hull skills verify ./skills       # exit 1 on any modified, missing, or unlisted file

uv run hull server start                 # serve Streamable HTTP at http://127.0.0.1:8000/mcp
```

`hull token hash` reads from piped stdin or a hidden prompt and refuses tokens passed as command-line arguments so secrets never land in shell history.

## Auth modes in `~/.n24q02m/<tool>/config.toml`

| `[server] auth` | Bind policy | Isolation |
|---|---|---|
| `no-auth` | Localhost only | Single shared namespace |
| `token` | Shared `token_hash` | Single shared namespace |
| `multi` | `users.toml` token table | One namespace per user under `subs/<sub>/` |

Wrong token returns `401`, disabled user returns `403`, and rate-limited requests return `429`.

## Shared model server pairing

`hull` itself does not execute ML models. For local embeddings and reranking across multiple tools, run [`fastretrieval-server`](/fastretrieval/quickstart/#shared-http-server-fastretrieval-server) and point each tool's `[models]` cell at `http://127.0.0.1:9800`.

## Next steps

- [hull Overview](/hull/overview/)
- [Source & development guide](https://github.com/n24q02m/hull)
