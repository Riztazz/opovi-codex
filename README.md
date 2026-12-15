# opovi-codex

The Opovi plugin for Codex. A person sends AI issues from their Opovi world, then invokes a fetch skill in Codex,
and Codex serves them with the world's own skills. Nothing waits and nothing wakes.

Status: built from opovi-agent-kit 0.2.0. Not yet tried against a live Opovi server.

## Install

Codex plugins have no settings of their own, so the token reaches Codex from an environment variable.

1. Make an agent token in Opovi, under Settings, You, Agent connection (it acts for 90 days).
2. Set it as `OPOVI_TOKEN` in your user environment, then start a new terminal so Codex sees it:

   - **Windows (PowerShell, persistent for your user):**
     ```powershell
     [Environment]::SetEnvironmentVariable("OPOVI_TOKEN", "<your-token>", "User")
     ```
   - **macOS (zsh):**
     ```zsh
     echo 'export OPOVI_TOKEN="<your-token>"' >> ~/.zshrc && source ~/.zshrc
     ```
   - **Linux (bash):**
     ```bash
     echo 'export OPOVI_TOKEN="<your-token>"' >> ~/.bashrc && source ~/.bashrc
     ```

3. Add the server from `config.toml.example` to `~/.codex/config.toml`. It points at the hosted install,
   `https://opovi.app`:

   ```toml
   [mcp_servers.opovi]
   url = "https://opovi.app/api/plugins/ai-handoff/mcp"
   bearer_token_env_var = "OPOVI_TOKEN"
   ```

   If you run your own Opovi install, put its address in place of `https://opovi.app`, with no trailing slash before
   `/api`:

   ```toml
   url = "https://<your install>/api/plugins/ai-handoff/mcp"
   ```

   `bearer_token_env_var` sends `Authorization: Bearer <token>` from `OPOVI_TOKEN` on every MCP call. (If your setup
   uses `env_http_headers` instead, map `"Authorization"` to an environment variable holding `"Bearer <token>"`.)

4. Install the plugin from https://github.com/Riztazz/opovi-codex (or copy `skills/fetch-list`, `skills/fetch-single`, and `skills/fetch-all`
   into `~/.agents/skills/`).

Then open Codex in any folder and invoke a skill. No folder is saved from Opovi: the world's role and skills are read
from the server with `read_harness`, and a world's skills no longer register as native skills in a folder.

To update: pull the latest `opovi-codex` repository and start Codex again. An Opovi server that needs a newer plugin
says so on the first claim (`ai-handoff.kit-outdated`).

To set a new token later, change `OPOVI_TOKEN` the same way and start Codex again.

Which steps were run: none. They come from Codex's documentation, as the plugin's author read it, and from the
`codex` 0.162.1 CLI's `mcp` and `plugin` commands, which neither set a token nor read one. Nothing here has run
inside Codex.

## Commands

| Skill | What Codex does |
|---|---|
| `$fetch-list [world]` | Shows your open issues of every world, or of the one world named, numbered oldest first. Serves none. |
| `$fetch-single <id or number>` | Serves one issue, by id or by its number in the list. With none, the oldest open one. |
| `$fetch-all [world]` | Serves every open issue of every world, or of the one world named, oldest first, one proposal each, then ends the turn. |

Arguments to `$fetch-single` are written directly after `$fetch-single` in your message (for example `$fetch-single 2`).
Each proposal waits in Opovi until you accept it. An Opovi server older than the plugin answers
`ai-handoff.harness-stale`, and the command tells you to update the server, with nothing claimed.

## Layout

```
.codex-plugin/plugin.json         name "opovi", version (= KIT_VERSION, set by the kit), skills "./skills/"
config.toml.example               the [mcp_servers.opovi] entry for ~/.codex/config.toml
skills/fetch-list/SKILL.md        written by opovi-agent-kit's sync.py
skills/fetch-single/SKILL.md      reads the id or number written after $fetch-single
skills/fetch-all/SKILL.md
KIT_VERSION                       the kit version these skills came from, sent to claim as kitVersion
```

The skills read nothing on your PC: the world's harness comes from the server with `read_harness`. They instruct Codex
never to run shell commands or edit files while serving issues.

## What it may do

- It calls ten Opovi tools, all on the Opovi server: `list_issues`, `claim`, `read_project`, `read_harness`,
  `read_map_format`, `read_map`, `read_pictures`, `submit_proposal`, `end_round`, `stop`.
- It holds no hook and no script.
- It reads only the issues of the token's own person, and changes nothing until that person accepts a proposal.

## Built from

The skills, `KIT_VERSION` and `.codex-plugin/plugin.json`'s `version` come from `opovi-agent-kit`. Change them there
and run its `sync.py`, never here by hand. `py -3 sync.py --check` in the kit fails when this repository differs.

## References

- Codex MCP: https://learn.chatgpt.com/docs/extend/mcp?surface=cli
- Codex authentication: https://learn.chatgpt.com/docs/auth
