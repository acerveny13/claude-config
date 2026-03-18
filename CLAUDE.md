# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this directory is

This is the Claude Code global configuration directory (`~/.claude`). It is not a software project with buildable code — it contains runtime configuration, conversation history, and plugin data for the Claude Code CLI.

## Directory structure

- `settings.json` — global Claude Code settings (e.g. custom plugin marketplaces)
- `.credentials.json` — auth credentials (never edit or commit)
- `projects/` — per-project conversation history (`.jsonl`) and memory files; subdirectory names are derived from the project path with slashes replaced by `--`
- `plugins/marketplaces/` — cloned plugin marketplace repos (e.g. `claude-plugins-official`); read-only, managed by Claude Code
- `plugins/blocklist.json` — plugins blocked from installation
- `backups/` — automatic backups of `.claude.json`
- `shell-snapshots/` — shell environment snapshots used by Claude Code sessions

## Memory system

Per-project memory lives in `projects/<project-id>/memory/`. Each memory file uses frontmatter (`name`, `description`, `type`) and an index file `MEMORY.md` in that same directory acts as a pointer index. Memory types: `user`, `feedback`, `project`, `reference`.

## Plugin marketplace

The official marketplace is cloned from `anthropics/claude-plugins-official`. Each plugin lives under `plugins/` or `external_plugins/` and contains a `.claude-plugin/plugin.json` descriptor and optionally an `.mcp.json` for MCP server configuration.
