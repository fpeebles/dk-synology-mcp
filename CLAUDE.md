# CLAUDE.md — dk-synology-mcp

## Instruction Routing

This file is for **project-specific** instructions — architecture, code conventions,
file locations, security rules. Anything tied to dk-synology-mcp.

For **Claude behavior** instructions — coordination protocols, session habits,
general patterns — use `~/.claude/instructions.md`.

**If a rule appears in both files, `instructions.md` wins.**

**Quick test:** "Would this instruction matter if we started a completely different project?"
If yes → `instructions.md`. If no → `CLAUDE.md`.

## Project Overview

MCP server for Synology NAS management: 87 tools across 15 service modules (File Station,
system info, Download Station, Cloud Sync, Hyper Backup, Container Manager, Task Scheduler,
Photos, packages, users/groups, shares, VMM, snapshots, Active Backup, connections).
This is a public fork of `vega-llc/dk-synology-mcp` (original author DRVBSS), v0.3.0 plus
local wrapper fixes from 2026-07-30.

## Architecture

- **Stack:** Python 3.10+, FastMCP from the `mcp` SDK, `synology-api` for the DSM calls,
  Pydantic, python-dotenv, treelib. Packaged with hatchling; entry point `synology-mcp`.
- **Transport:** stdio only. `main()` calls `mcp.run()` with no arguments, so the
  `--transport sse --port 8080` lines in the Dockerfile and compose comments do not work yet.
- **Config:** `utils/config.py` reads `SYNOLOGY_NAS<N>_*` env vars (N = 1..9) plus
  `SYNOLOGY_DEFAULT_NAS` and `SYNOLOGY_LOG_LEVEL`, from the environment or `.env`.
- **Connections:** `utils/connection.py` `ConnectionManager` creates `synology-api` clients lazily and caches one per NAS + service.
  Every tool takes an optional `nas` argument; omitted means the default NAS.
- **Tools:** each `tools/<module>.py` exposes `register_<module>_tools(mcp)`; `server.py`
  imports and registers them all at import time.

## Key Files

| File | Purpose |
|---|---|
| `src/synology_mcp/server.py` | FastMCP server, tool registration, `main()` |
| `src/synology_mcp/utils/config.py` | Env-var config loader (multi-NAS) |
| `src/synology_mcp/utils/connection.py` | Multi-NAS `ConnectionManager` |
| `src/synology_mcp/utils/formatters.py` | Response formatting helpers |
| `src/synology_mcp/tools/*.py` | 15 tool modules (counts in `README.md`) |
| `.env.example` | Config template (copy to `.env`, which is gitignored) |
| `Dockerfile` / `docker-compose.yml` | Container build (stdio) |
| `README.md` | Install, config, client setup, changelog |
| `ROADMAP.md` | Phased roadmap |
| `repo-context.json` | Machine-readable context for AI partners |

## Code Conventions

- New tools follow the existing pattern: a `register_*_tools(mcp)` function with
  `@mcp.tool(...)` closures that resolve the connection manager lazily and take a Pydantic
  params model with an optional `nas` field.
- `synology-api` method names often differ from DSM API names. Check the method on the
  installed package (introspection) before calling it; where the package lacks a call,
  use `request_data()` against the DSM API directly (see `shares.py`, `package.py`).
- Keep the README tool counts and changelog in step with the code.

## Security

- Never commit `.env` or NAS credentials. `.env` is gitignored; `.env.example` holds only
  placeholders. This repo is **public**: no hostnames, IPs, account names or passwords from
  a real deployment in docs or code.
- Use a dedicated NAS service account, not a personal admin login. Most DSM APIs need
  `administrators` group membership, so treat the account as privileged.
- Destructive tools exist (delete, move, VM power-off, container stop, snapshot delete,
  package stop, scheduled-task run). Confirm with the user before calling them.
- `CERT_VERIFY=false` is common with DSM self-signed certs. Prefer a hostname that matches
  the certificate and turn verification on where you can.
