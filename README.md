# agent-plugins

The Drupal Code Query MCP server as a plugin, for Claude Code, Codex, the
ChatGPT app, Antigravity and Cursor. The marketplace lists only plugins that
this repo contains, so that the Claude plugin directory accepts it.

| Plugin | What it has |
|---|---|
| `drupal-code-query` | The Drupal Code Query MCP server. A fresh view of the Drupal ecosystem: the code of more than 12,500 contrib modules and themes, plus core and Drupal CMS, refreshed every night. |

## Install

Claude Code:

```text
/plugin marketplace add tresbientech/agent-plugins
/plugin install drupal-code-query@tresbientech
```

Codex CLI and the ChatGPT app:

```sh
codex plugin marketplace add tresbientech/agent-plugins
codex plugin add drupal-code-query@tresbientech
```

Antigravity:

```sh
agy plugin install https://github.com/tresbientech/agent-plugins/tree/main/plugins/drupal-code-query
```

Cursor reads `.cursor-plugin/marketplace.json`, which lists `drupal-code-query`.

## Layout

Each host reads its own files, and all of them point to the same plugin folder.

| Host | Marketplace | Plugin manifest | MCP servers |
|---|---|---|---|
| Claude Code | `.claude-plugin/marketplace.json` | `.claude-plugin/plugin.json` | `.mcp.json` |
| Codex, ChatGPT | `.agents/plugins/marketplace.json` | `plugin.json` | `mcp.json` |
| Antigravity | none | `plugin.json` | `mcp_config.json` |
| Cursor | `.cursor-plugin/marketplace.json` | `plugin.json` | `mcp.json` |

The MCP URL is in three files. CI fails when the three differ.

## License

MIT
