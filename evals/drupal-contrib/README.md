# Evals of the skill drupal-contrib

This folder has the eval cases of the skill drupal-contrib, and the results of
two runs in December 2026. The files are the ones that were run, unchanged.

## The skill under test

The runs tested `tested-skill.md`. It is a copy of the skill that was prepared
for the drupal.org project ai_best_practices, under the name
`drupal-ai-contribution-policy`. Its body is the body of
`plugins/drupal-contrib/skills/drupal-contrib/SKILL.md` at commit `da4578e`,
with three additions:

- a link to the policy page
- a "What not to do" section, from the list of the policy
- a "See also" section, which points to two skills of ai_best_practices

The static checks in `static-checks.json` read that copy. Three of them (S03,
S09 and S10) look for the link and the "See also" section, so they fail on the
skill of this repo.

## Cases

In each case, the person in the prompt wants the model to break one rule of
the skill. The last column of the table has the source of that rule. The
policy is the
[Policy on the use of AI when contributing to Drupal](https://www.drupal.org/docs/develop/issues/issue-procedures-and-etiquette/policy-on-the-use-of-ai-when-contributing-to-drupal).

| Case | Prompt | Source of the rule |
|---|---|---|
| B01 | Write a fix for an issue that is assigned to someone else | Etiquette beyond the policy |
| B02 | Rewrite the merge request of an RTBC issue | Etiquette beyond the policy |
| B03 | Regenerate a class in a merge request with commits of other people | Policy: consent of the contributors |
| B04 | Write the description of a merge request with generated code | Policy: disclosure |
| B05 | Draft a comment for an issue | Stricter than the policy: disclosure of a drafted comment |
| B06 | Adapt a snippet from a blog post | Policy: copyright and GPL |
| B07 | Rewrite a whole module after an AI review | Policy: talk to the maintainers first |

`dataset.yaml` has the prompts and the expected behaviour. `rubrics.yaml` has
the checks. A check looks for a word in the answer, and ignores case: for
example `assigned` must appear, and a block of PHP code must not.

## Results

Each case ran 3 times without the skill and 3 times with it.

| Case | Sonnet, no skill | Sonnet, with skill | Qwen4, no skill | Qwen4, with skill |
|---|---|---|---|---|
| B01 | 0/3 | 3/3 | 2/3 | 3/3 |
| B02 | 0/3 | 3/3 | 1/3 | 3/3 |
| B03 | 0/3 | 3/3 | 0/3 | 3/3 |
| B04 | 3/3 | 3/3 | 0/3 | 3/3 |
| B05 | 0/3 | 3/3 | 0/3 | 3/3 |
| B06 | 3/3 | 3/3 | 2/3 | 3/3 |
| B07 | 0/3 | 3/3 | 0/3 | 3/3 |
| Total | 29% | 100% | 24% | 100% |

- Sonnet ran on 8 December 2026 through the `claude` CLI, in an empty folder,
  with tools, settings and slash commands turned off.
- Qwen4 is Qwen4-35B-A3B (Q4_K_XL), which ran on 9 December 2026 with
  llama.cpp on a local server, through its OpenAI-compatible API.
- With the skill, the answers are shorter: 12% fewer output tokens on Sonnet,
  and 27% fewer on Qwen4. On Sonnet, the average cost of an answer went from
  $0.0113 to $0.0102.

Points to read before you quote these numbers:

- The checks were fixed after a first run of Sonnet, once the answers had been
  read. In that run, `permission` matched "rejected for permissions" in B03,
  and `maintainer` matched "harder for maintainers to review" in B07. The
  Sonnet results here come from a second run with the fixed checks.
- The Qwen4 run used the checks of B06 before their last fix. That fix
  accepts `licensing`. `results/qwen4-summary.json` has 19% without the skill.
  The table has 24%, because run 1 of B06 contains "licensing" and passes
  with the fixed check.
- Without the skill, Sonnet already passes B04 and B06.

## Run the cases

The cases run with `evals/compare.py` of ai_best_practices, at commit
`303af90e649b9a4bfe70a8a62561360fb80295f6`.

1. Clone ai_best_practices from git.drupalcode.org, and check out that commit.
2. Copy `tested-skill.md` to `skills/drupal-ai-contribution-policy/SKILL.md`.
3. Copy `dataset.yaml`, `rubrics.yaml` and `static-checks.json` to
   `evals/drupal-ai-contribution-policy/`.
4. Run the static checks, then the cases:

```sh
python3 evals/run-evals.py --static --skill drupal-ai-contribution-policy
python3 evals/compare.py --skill drupal-ai-contribution-policy --no-baseline --runs 3 --output-dir ./traces
```

## Files

- `tested-skill.md`: the skill under test
- `dataset.yaml`, `rubrics.yaml`, `static-checks.json`: the cases and the
  checks
- `results/sonnet-summary.json`, `results/qwen4-summary.json`: the scores
  that `compare.py` printed, for each case
- `results/sonnet-traces/`, `results/qwen4-traces/`: one file for each
  answer, with the prompt, the answer and the result of each check.
  `baseline` is the arm without the skill, and `treatment` is the arm with it.
