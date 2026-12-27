# claude-harness

Claude Code skills, hooks, and session tools from [Robert Nyborg](https://github.com/robertmnyborg). This repo is the catalog: one marketplace that installs any of them.

## What changed on 2026-12-26

- [claude-guardrails](https://github.com/robertmnyborg/claude-guardrails): four new hooks. They stop a fan-out of subagents from inheriting the most expensive model, tell an oversized subagent to hand back, flag a memory index too big to load, and hold a PR until a second model has reviewed it. The commit gate now ties test evidence to the exact code.
- [cmux-agent-kit](https://github.com/robertmnyborg/cmux-agent-kit): the spin-off script and the sidebar run on cmux 2.0.
- [agent-overworld](https://github.com/robertmnyborg/agent-overworld): installs from one clone. It used to need a script that was not public.
- [plan-notes](https://github.com/robertmnyborg/plan-notes): the ledger logs decisions made in chat, the risk each one accepts, and how it turned out.
- [skill-eval](https://github.com/robertmnyborg/skill-eval) (retro), [everyday-agent-skills](https://github.com/robertmnyborg/everyday-agent-skills) (tool-fit), [ux-evidence](https://github.com/robertmnyborg/ux-evidence) and [principal-reps](https://github.com/robertmnyborg/principal-reps): new steps in each skill.

## Install

Install every skill at once:

```
/plugin marketplace add robertmnyborg/claude-harness
/plugin install all-skills@claude-harness
```

`all-skills` installs the seven plugins in the table below. To take just one, install it by name instead, e.g. `/plugin install skill-eval@claude-harness`.

Codex, Cursor, and other agents that read `SKILL.md` can use the [skills CLI](https://skills.sh) on any skill repo below: `npx skills add robertmnyborg/<repo>`.

<table>
  <tr>
    <td width="33%" align="center"><a href="https://github.com/robertmnyborg/skill-eval"><img src="https://raw.githubusercontent.com/robertmnyborg/skill-eval/main/docs/images/skill-eval/cover.png" alt="skill-eval: A/B test whether a skill helps"></a></td>
    <td width="33%" align="center"><a href="https://github.com/robertmnyborg/analyst-rigor-skills"><img src="https://raw.githubusercontent.com/robertmnyborg/analyst-rigor-skills/main/docs/images/causal-claim/cover.png" alt="causal-claim: red-team a group comparison before running it"></a></td>
    <td width="33%" align="center"><a href="https://github.com/robertmnyborg/plan-notes"><img src="https://raw.githubusercontent.com/robertmnyborg/plan-notes/main/docs/images/plan-notes/cover.png" alt="plan-notes: inline review notes on a plan"></a></td>
  </tr>
  <tr>
    <td align="center"><a href="https://github.com/robertmnyborg/cmux-agent-kit"><img src="https://raw.githubusercontent.com/robertmnyborg/cmux-agent-kit/main/docs/images/spinoff/cover.png" alt="spinoff: move a side thread into a fresh session"></a></td>
    <td align="center"><a href="https://github.com/robertmnyborg/ux-evidence"><img src="https://raw.githubusercontent.com/robertmnyborg/ux-evidence/main/docs/images/ux-evidence/cover.png" alt="ux-evidence: evidence before UI code"></a></td>
    <td align="center"><a href="https://github.com/robertmnyborg/product-thinking"><img src="https://raw.githubusercontent.com/robertmnyborg/product-thinking/main/docs/images/product-thinking/cover.png" alt="product-thinking: from idea to build-ready plan"></a></td>
  </tr>
</table>

## The bar

- Each repo starts from a failure I counted: a wrong answer an agent shipped, or a cost I measured. The tables below name the number where one exists.
- Deterministic work runs as a script. The model handles judgment only.
- Hooks and gates ship with tests you can run on your machine before you trust them.
- I run [skill-eval](https://github.com/robertmnyborg/skill-eval) to decide what stays. A skill that scores worse loaded than unloaded gets cut.
- Each skill's README says what you should see when it works, under "It's working if".

[SCOPE.md](./SCOPE.md) holds the full bar and how issues are judged against it.

Every skill here starts on its own when the task fits, and you can also type `/<skill-name>`. None is typed-only, because none of them spends money or acts outside the session until you ask it to.

## Install with the marketplace

| Plugin | What it does | Skills |
|---|---|---|
| [skill-eval](https://github.com/robertmnyborg/skill-eval) | Runs a skill with and without, judges both arms, reports the pass-rate delta. A public skill scored 77% loaded vs 97% without it. | skill-eval, retro |
| [analyst-rigor-skills](https://github.com/robertmnyborg/analyst-rigor-skills) | Stops an agent from fabricating causal claims, root causes, quotes, personas, and strategies | causal-claim, metric-diagnosis, trustworthy-insights, job-card, strategy-check |
| [everyday-agent-skills](https://github.com/robertmnyborg/everyday-agent-skills) | Writes steps someone else can follow, judges a tool before you adopt it and reads an add-on's files for injection, decodes a confusing message, reads Reddit and X read-only | procedure-writing-rules, tool-fit, explain-message, social-research |
| [ux-evidence](https://github.com/robertmnyborg/ux-evidence) | Makes the agent name the user, the pain, and the kill metric before it writes UI code, then prove each on a screenshot | ux-evidence |
| [product-thinking](https://github.com/robertmnyborg/product-thinking) | Walks a non-engineer from an idea to a build-ready plan, one question at a time; designs and judges AI feature evals; drafts cold outreach | product-thinking, eval-design, ai-launch-review, cold-outreach |
| [self-review-evaluator](https://github.com/robertmnyborg/self-review-evaluator) | Rates a self-review against your leveling framework and plans the gap to the next level | self-review-evaluator |
| [principal-reps](https://github.com/robertmnyborg/principal-reps) | Timed interview reps that train the Principal-level PM answer pattern and show where you over-rate yourself | principal-reps |

Install one with `/plugin install <plugin>@claude-harness`.

## Install from the repo

These need scripts on your PATH or entries in `settings.json`, so each README walks you through it.

| Repo | What it does | The number behind it |
|---|---|---|
| [claude-guardrails](https://github.com/robertmnyborg/claude-guardrails) | Hooks that enforce rules a CLAUDE.md file can't, plus a second-model code review | Chained `sleep` calls fell from 138 a week to 1 after a 10-line hook. Claude plus Gemini caught 77% of 24 real bugs; Claude twice caught 67% |
| [cmux-agent-kit](https://github.com/robertmnyborg/cmux-agent-kit) | Spin off, pair, and split Claude Code sessions in cmux, plus a sidebar that shows which one needs you | One 8-day session cost 48% of two weeks of spend |
| [plan-notes](https://github.com/robertmnyborg/plan-notes) | Inline `@@` review notes on a plan, answered in one pass, with a decision ledger that also reads finished sessions | 102 saved plans produced 0 ledger entries, because most choices are made in chat |
| [agent-overworld](https://github.com/robertmnyborg/agent-overworld) | Live map of every agent session in cmux 2.0, with status and last-reply recap | |
| [harness-doctrine](https://github.com/robertmnyborg/harness-doctrine) | Four questions that decide where a model belongs in a harness | A 70-line normalizer hit 99.89% recall in 2 s; a local 30B model hit 94.95% in 2.6 h |

## License

This catalog is MIT. Each linked repo carries its own license file.
