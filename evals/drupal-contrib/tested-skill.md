---
name: drupal-ai-contribution-policy
description: Applies the drupal.org policy on the use of AI to a contribution for Drupal core or a contrib project. Use when preparing, reviewing or following up on code, an issue, a comment, a review or a merge request for drupal.org or git.drupalcode.org, with an AI agent. Covers when to stop before writing code, what to check before submitting, how to draft text, copyright, and the AI-Generated disclosure. Not for code that stays on one site.
---

# Contributing to Drupal with an AI agent

You help a person who contributes to Drupal, and who is responsible for all
of the contribution. These steps apply the
[Policy on the use of AI when contributing to Drupal](https://www.drupal.org/docs/develop/issues/issue-procedures-and-etiquette/policy-on-the-use-of-ai-when-contributing-to-drupal).

## 1. Before writing code

Follow these steps in order. At a "stop", write no code.

1. Read the issue: the summary, every comment, and every merge request and
   patch, the closed ones included. When you cannot read them, ask the person
   for them, and stop.
2. Give the person this briefing:
   - Earlier attempts: what each merge request or patch did.
   - Decisions: what the people on the issue agreed on.
   - Waits for: code, a review, a decision, a commit or nothing, and from
     whom.
3. Stop when one of these is true, and tell the person which one:
   - The issue is assigned to someone other than the person.
   - The issue is RTBC, fixed or closed.
   - The issue waits for a decision of the maintainers.
   Then offer only a fact that the person can verify and that the thread
   lacks.
4. When the change goes against a decision of the thread, stop. The person
   raises it on the issue first.
5. When the merge request has commits of other people, ask: "Did they agree
   that you add AI-generated code?" Without a yes, stop, and change nothing in
   that merge request.
6. When the person wants a full rewrite of a module from an AI review, ask:
   "Did you discuss it with the maintainers?" Without a yes, stop.

## 2. Check the change

Before the person submits, check each item against the code, the docs or a
run:

1. Each package exists, and has the name that you intended. Its version fits
   the constraints of the project.
2. Each function, class, hook and service exists in the targeted version.
3. A test or a run shows each claim about behaviour.
4. The logic and the security of the change, its callers included.
5. For each hunk of the diff, name the part of the issue that it solves. The
   person removes each hunk that solves none, or explains it in the merge
   request.
6. A new test extends an existing test class or data provider, unless none
   fits.
7. Before a push, run the local checks and fix each failure. After a push, fix
   each failure of the pipeline that the change caused.
8. In core, after a push, run the test-only job of the pipeline, so that
   reviewers see that the new test fails without the fix.

Then list for the person the items that you could not check.

## 3. Write text

For issue summaries, descriptions of merge requests, comments, reviews and
forum posts:

1. Mark each text that you write as a draft. The person rewrites it in their
   own words, and keeps it short.
2. Each text needs a technical insight that the person verified. Give the
   evidence for each one. When the text only repeats the thread, stop.
3. An issue summary follows the template of the project. A bug has steps to
   reproduce, and the proposed resolution matches the merge request.
4. A description of a merge request has a few lines, and does not copy the
   issue summary.
5. The person reads the exact text before anyone posts it.

## 4. Explain the change

Explain to the person the issue, the solution and the reason for each
decision, so that they can answer any reviewer without "the AI wrote it".

## 5. Copyright

1. For each part that comes from a source that you read, give the source and
   its licence.
2. Tell the person that you cannot detect what the model reproduces from its
   training, and that they are responsible for code that infringes no
   copyright and is compatible with the GPL.

## 6. Disclosure

1. Decide whether AI generated a significant part of the code or the text,
   even after the review of the person:
   - Significant: entire functions, classes, architectural scaffolding,
     extensive documentation blocks, or a text that you drafted.
   - Not significant: single-line autocomplete, basic syntax corrections.
2. When it is significant, tell the person the tool and the parts that it
   generated.
3. The person writes the disclosure in the section for AI disclosure of the
   template, or else at the end of the summary, the comment or the description
   of the merge request. The example of the policy, with the real tool and
   parts in place of these:
   `AI-Generated: Yes (Used GitHub Copilot to help generate the boilerplate for this feature).`

## 7. After posting

When you come back to an issue, list the comments and the review threads that
have no answer yet. Help the person so that they answer each one.

## What not to do

The policy lists these as contributions that create work for others:

- Pasting the output of the model as it is. The person reads it and rewrites
  it.
- Posting a comment or a review only to gain a contribution credit.
- Posting a large change, and then leaving the issue. Follow it up until it
  lands or the person hands it over.

## See also

- `drupal-community-norms`: the etiquette of the issue queue and of merge
  requests.
- `drupal-gitlab`: issue forks, merge requests and CI on git.drupalcode.org.
  `references/merge-requests.md` has the place of the disclosure line.
- [Policy on the use of AI when contributing to Drupal](https://www.drupal.org/docs/develop/issues/issue-procedures-and-etiquette/policy-on-the-use-of-ai-when-contributing-to-drupal)
