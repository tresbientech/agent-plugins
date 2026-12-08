# drupal-contrib

A skill that applies the drupal.org
[Policy on the use of AI when contributing to Drupal](https://www.drupal.org/docs/develop/issues/issue-procedures-and-etiquette/policy-on-the-use-of-ai-when-contributing-to-drupal).

In Claude Code:

```text
/plugin install drupal-contrib --marketplace tresbientech/agent-plugins
```

The install steps for the other agents are in the
[README of the repo](../../README.md#install).

## Tests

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
