# Drupal plugins for coding agents

Plugins by [Très Bien Tech](https://tresbien.tech) for Claude Code, Codex, the
ChatGPT app, Antigravity, Cursor and other agents.

## Plugins

### drupal-code-query

A fresh view of the Drupal ecosystem: the code of more than 12,500 contrib
modules and themes, plus core and Drupal CMS, refreshed every night, and the
API docs of core and contrib. The plugin
connects the agent to the MCP server of Drupal Code Query. The tools are
listed at [mcp.tresbien.tech](https://mcp.tresbien.tech).

Outside Claude Code, the plugin also has a skill, `drupal-upgrade`. The agent
scans the site, checks its patches after `composer update`, and re-rolls the
patches that conflict. It then checks each patch file that it wrote with
`git apply --numstat`.

The plugin sends each tool call to `mcp.tresbien.tech`. When you check a site or
its patches, the agent sends `composer.json`, `composer.lock` and the patches.
For a large lock file, it runs a `curl` command that uploads the files to
`api.tresbien.tech`. Très Bien Tech runs both servers in France, and deletes these
files 12 months after it last received them. The
[privacy policy](https://mcp.tresbien.tech/privacy) has the details.

```text
Which contrib modules still call drupal_set_message()?
What does my site need to move to Drupal 11?
```

In Claude Code, skip this plugin if you already added the claude.ai connector
of Drupal Code Query.

### drupal-contrib

A skill that applies the drupal.org
[Policy on the use of AI when contributing to Drupal](https://www.drupal.org/docs/develop/issues/issue-procedures-and-etiquette/policy-on-the-use-of-ai-when-contributing-to-drupal).
The agent reads the whole issue, and writes no code when the issue is assigned
to someone else, is RTBC or waits for a decision. It checks the change, and
gives the facts for the AI disclosure. The person stays responsible for
everything that is posted.

```text
Help me work on https://www.drupal.org/i/3635987
```

The [README of the plugin](plugins/drupal-contrib/README.md) has the results of
tests on several models.

## Install

Claude Code:

```text
/plugin marketplace add tresbientech/agent-plugins
/plugin install drupal-code-query@tresbientech
/plugin install drupal-contrib@tresbientech
```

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

Other agents, with the [skills CLI](https://skills.sh). It installs only the
skills. `drupal-upgrade` also needs the MCP server at
`https://mcp.tresbien.tech/mcp`, which you add in the settings of the agent:

```sh
npx skills add tresbientech/agent-plugins --skill drupal-contrib
npx skills add tresbientech/agent-plugins --skill drupal-upgrade
```

## Support

Report a problem in the
[issues](https://github.com/tresbientech/agent-plugins/issues) of this repo.

## About

[Très Bien Tech](https://tresbien.tech), a Drupal contributor for a long time,
runs Drupal Code Query and maintains these plugins.

## License

MIT

Drupal is a registered trademark of Dries Buytaert.
