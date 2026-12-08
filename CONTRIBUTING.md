# Contributing

The plugin directory of Claude accepts a marketplace only when it lists plugins
of its own repo. The marketplaces here list only the plugins in this repo.

## Layout

Each host reads its own files, and all of them point to the same plugin folder.

| Host | Marketplace | Plugin manifest | MCP servers |
|---|---|---|---|
| Claude Code | `.claude-plugin/marketplace.json` | `.claude-plugin/plugin.json` | `.mcp.json` |
| Codex, ChatGPT | `.agents/plugins/marketplace.json` | `.codex-plugin/plugin.json` | `mcp.json` |
| Antigravity | none | `plugin.json` | `mcp_config.json` |
| Cursor | `.cursor-plugin/marketplace.json` | `plugin.json` | `mcp.json` |

Every host reads skills from the `skills/` folder of the plugin.

Codex reads `.codex-plugin/plugin.json` before the root `plugin.json`. Its
`interface` block has the display name, the developer name and the example
prompts. The shared schema of the root manifest has no field for them. Keep
the version, the description and the author the same in every manifest.

## Checks

The MCP URL of a plugin is in three files. CI fails when a plugin has only some
of the three files, or when its three URLs differ.

Validate a plugin before a pull request:

```sh
claude plugin validate plugins/<name> --profile directory
```
