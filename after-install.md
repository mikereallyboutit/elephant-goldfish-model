# Elephant-Goldfish Model on Hermes Agent

> Unofficial fork of Google's [Elephant-Goldfish Model](https://github.com/google/elephant-goldfish-model),
> Apache-2.0, not an officially supported Google product. See `NOTICE` for
> what this fork changes.

EGM is installed as a portable Agent Plugins package. Its eight skills are
registered in this profile and appear in the agent's skill list:

| Skill | Use it to |
| --- | --- |
| `egm-brainstorm` | turn a rough idea into an aligned brief |
| `egm-draft` | write the design document from that brief |
| `egm-review` | run the five-phase Goldfish review on a document |
| `egm-review-loop` | audit documents against your own standards |
| `egm-resolve` | apply reviewer findings through approval gates |
| `egm-lite` | run the short protocol for small changes |
| `egm-bootstrap` | write directory README contracts across a repository |
| `egm-drift-report` | report where documents and code disagree |

## Start

Ask in chat, naming the skill and the file, for example:

```text
Use the egm-review skill on docs/designs/webhooks.md
```

The skills are namespaced (`egm:egm-review`), so they do not collide with a
skill of the same name from another plugin.

## What Hermes must have

* The **delegation** toolset. Goldfish reviewers run as subagents with fresh
  conversations; without a subagent tool the review stops instead of running in
  the drafting conversation.

## Bundled resources

The skills read `agents/*.md`, `resources/document_standards/` and
`resources/execution_instructions.md` from the plugin root two directories above
each skill folder. If a skill-relative read fails, resolve the plugin root with:

```text
hermes plugins show egm --json
```

## Limit: reviewer isolation is by instruction, not by sandbox

Hermes has no per-call tool filter for subagents, so a reviewer inherits the
parent's tools. Hermes cannot prove read-only reviewers, which EGM's own
acceptance gate requires. For a review that must be enforced read-only, run it
in a profile whose toolset has no write or terminal tools.
