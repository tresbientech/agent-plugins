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

Every host reads skills from the `skills/` folder of the plugin, except Claude
Code for `drupal-code-query`.

In a plugin with an MCP server, the files for Claude Code are in a `claude/`
subfolder, and the Claude marketplace points to that folder. The check of the
plugin directory of Claude fails on a `mcp.json` that has fields of another
host, such as the `extensions` block for OpenAI. Submit the `claude/` folder to
the directory.

Claude Code reads only the `claude/` folder, which has no skill.

Codex reads `.codex-plugin/plugin.json` before the root `plugin.json`. Its
`interface` block has the display name, the developer name and the example
prompts. The shared schema of the root manifest has no field for them. Keep
the version, the description and the author the same in every manifest.

The folders that Claude reads, `plugins/drupal-code-query/claude/` and
`plugins/drupal-contrib/`, have no image. The plugin directory of Claude refuses
an update that adds one. Set the icon of a listing in the developer portal. The
icons in `plugins/drupal-code-query/assets/` are for the other hosts.

## Checks

The MCP URL of a plugin is in three files. CI fails when a plugin has only some
of the three files, or when its three URLs differ.

Validate a plugin before a pull request:

```sh
claude plugin validate plugins/drupal-contrib --profile directory
claude plugin validate plugins/drupal-code-query/claude --profile directory
```
