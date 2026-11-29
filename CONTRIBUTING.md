# Add a skill

A skill writes down how a good analyst, fundraiser or data lead does one job,
so that an AI assistant can do it properly for a charity. This way in suits
charity digital leads and people who write prompts. You write mostly plain
English. You need a terminal and [uv](https://docs.astral.sh/uv/) to run the
checks, and Claude Code to run the tests.

The shared [contributing guide](https://github.com/KindTechUK/.github/blob/main/CONTRIBUTING.md)
and [AI policy](https://github.com/KindTechUK/.github/blob/main/AI_POLICY.md)
apply here. [AGENTS.md](AGENTS.md) holds the full rules. This page is the
short version, with the template and the checklist.

## What makes a good skill

- **One job**, that a charity worker would ask for in their own words.
- **It beats the assistant alone.** Its tests are run with the skill and
  without it, and it ships only if it does better.
- **Figures come from a tool**, such as the `uk-open-data` command. They never
  sit in the skill's text, and the assistant never gives one from memory.
- **Totals, never rows.** A skill never asks for, repeats or works from a
  record about one person.
- **It works in any assistant.** It does not name one.

## Where it goes

| Folder | For skills about |
| --- | --- |
| `plugins/uk-nonprofit/` | UK charity practice: fundraising, regulation, reporting, policies |
| `plugins/uk-open-data/` | Answering a charity's questions with UK open data |
| `plugins/research/` | Research that keeps a source for every finding |
| `sandbox/` | Drafts that are not ready for a plugin yet |

## Before you start: the template

Open an [issue](https://github.com/KindTechUK/plugins/issues) and paste this
in, filled in. Wait for a reply before you write the skill.

```markdown
**The job:** what the skill produces, such as a draft section of a bid
**Who asks for it:** the role, and the words they would type
**What goes wrong today:** what the assistant gets wrong without a skill.
Try the task three times and write down what happened.
**What it must never do:** for example, invent a funder or quote a figure
without its source
**Where its facts come from:** a tool, or a published source with a date
**Which folder:** uk-nonprofit, uk-open-data, research or sandbox
```

When you write the skill itself, start from
[`templates/SKILL.md`](templates/SKILL.md). It has the sections every skill
needs and the standard Guardrails block.

## Steps

1. Agree the job in the issue.
2. Do the task three times with no skill, and write down what went wrong.
3. Turn those failures into at least three test cases, including one request
   the skill should leave alone. Record how the assistant scores without the
   skill. [Tests for a skill](AGENTS.md#tests-for-a-skill) shows the layout.
4. Copy `templates/SKILL.md` into `sandbox/<skill-name>/SKILL.md`. Write only
   as much as it takes to pass the cases.
5. Run the cases with the skill, and keep going until it beats the assistant
   alone. Each run is a real model run, so it costs money. Set a ceiling on
   every run, and say in the issue if the cost is a problem.
6. Move the folder into the right plugin, add `evals/triggers.json` and
   `evals/benchmark.json`, run the checks below, and open a pull request.

The checks are free and call no model:

```bash
uv sync
uv run ruff format --check .
uv run ruff check .
uv run pytest
uv run python scripts/lint_skills.py
```

## Checklist

Copy this into your pull request and tick each line.

```markdown
- [ ] A maintainer replied to the issue for this skill
- [ ] `name` matches the folder name
- [ ] `description` is in the third person, says what the skill produces and
      when to use it in a charity worker's words, and when not to
- [ ] `metadata` has `owner`, `version`, `maturity`, `supervision` and `reviewed`
- [ ] `SKILL.md` has Before you start, Steps, Output, Gotchas, Guardrails, and
      Sources and freshness, and is 500 lines or fewer
- [ ] The Guardrails block is the standard one, word for word
- [ ] No assistant is named in the skill
- [ ] Facts that change come from a tool or a dated file in `references/`
- [ ] Any invented postcode ends in C, I, K, M, O or V
- [ ] At least three cases, `triggers.json` with eight requests that should load
      the skill and eight that should not, and `benchmark.json`
- [ ] `benchmark.json` shows the skill beats the assistant alone
- [ ] No data about a real person anywhere
- [ ] The four checks pass
- [ ] Commits are signed off (`git commit -s`)
- [ ] The pull request says which tools helped, or "None", and whether the
      cases were run again
```

## Ideas to start from

These come from questions charities have asked about AI.

- A safe-to-share check, before a charity puts a document into an AI tool.
- An AI starting plan, and a proportionate AI policy drafted from the
  charity's own answers.
- Themes from free-text feedback: take out what identifies people, group the
  comments and count them, with a step where a person reviews the themes.
- More test cases for the first skill, written from real bid questions.

Issues for this way in carry the
[`lane: skill`](https://github.com/KindTechUK/plugins/labels/lane%3A%20skill)
label.
