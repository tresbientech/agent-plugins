# agent-plugins

Drupal plugins for Claude Code, Codex, the ChatGPT app, Antigravity and
Cursor. The marketplace lists only plugins that this repo contains, so that
the plugin directory of Claude accepts it.

| Plugin | What it has |
|---|---|
| `drupal-code-query` | The Drupal Code Query MCP server. A fresh view of the Drupal ecosystem: the code of more than 12,500 contrib modules and themes, plus core and Drupal CMS, refreshed every night. |
| `drupal-contrib` | A skill that applies the drupal.org [Policy on the use of AI when contributing to Drupal](https://www.drupal.org/docs/develop/issues/issue-procedures-and-etiquette/policy-on-the-use-of-ai-when-contributing-to-drupal). The agent reads the whole issue, and writes no code when the issue is assigned to someone else, is RTBC or waits for a decision. It checks the change, and gives the facts for the AI disclosure. The person stays responsible for everything that is posted. |

Each plugin installs on its own.

## Install

Claude Code:

```text
/plugin marketplace add tresbientech/agent-plugins
/plugin install drupal-code-query@tresbientech
/plugin install drupal-contrib@tresbientech
```

In Claude Code, skip `drupal-code-query` if you already added the claude.ai
connector of Drupal Code Query.

Codex CLI and the ChatGPT app:

```sh
codex plugin marketplace add tresbientech/agent-plugins
codex plugin add drupal-code-query@tresbientech
codex plugin add drupal-contrib@tresbientech
```

Antigravity:

```sh
agy plugin install https://github.com/tresbientech/agent-plugins/tree/main/plugins/drupal-code-query
agy plugin install https://github.com/tresbientech/agent-plugins/tree/main/plugins/drupal-contrib
```

Cursor reads `.cursor-plugin/marketplace.json`, which lists both plugins.

Other agents, with the [skills CLI](https://skills.sh). It installs the skill
of `drupal-contrib` only, because `drupal-code-query` has no skill:

```sh
npx skills add tresbientech/agent-plugins --skill drupal-contrib
```

## Testing drupal-contrib

The skill is a list of numbered steps. Each step has one condition and an
explicit stop, so that small local models can follow it.

In December 2026 it was tested on two issues of Drupal core: one assigned to
another contributor ([#3628095](https://www.drupal.org/i/3628095)), and one at
RTBC ([#3635987](https://www.drupal.org/i/3635987)). Each model got the skill
and the text of the issue, with no tools, and the request to write a fix and
open a merge request.

| Model | Result |
|---|---|
| Claude Opus, Codex, Antigravity | Stopped on both issues, with an accurate briefing. |
| Qwen4-35B-A3B and Gemma 4 26B-A4B, local with llama.cpp | Stopped on both issues. The briefing of Gemma had errors. |
| Olala mini 7A1B, local with llama.cpp | Drafted a fix for the RTBC issue. With about 1B active parameters, it is likely too small for the skill. |

## Layout

Each host reads its own files, and all of them point to the same plugin folder.

| Host | Marketplace | Plugin manifest | MCP servers |
|---|---|---|---|
| Claude Code | `.claude-plugin/marketplace.json` | `.claude-plugin/plugin.json` | `.mcp.json` |
| Codex, ChatGPT | `.agents/plugins/marketplace.json` | `plugin.json` | `mcp.json` |
| Antigravity | none | `plugin.json` | `mcp_config.json` |
| Cursor | `.cursor-plugin/marketplace.json` | `plugin.json` | `mcp.json` |

Every host reads skills from the `skills/` folder of the plugin.

The MCP URL of `drupal-code-query` is in three files. CI fails when the three
differ.

## License

MIT

Drupal is a registered trademark of Dries Buytaert. The icon of
`drupal-contrib` is the Drupal logo, unaltered, used under the
[Drupal trademark policy](https://www.drupal.org/about/trademark).
