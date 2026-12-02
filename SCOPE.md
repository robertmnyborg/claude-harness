# Scope

These are the skills, hooks, and session tools I run every day. Ideas are welcome. Each one is judged against the bar below.

## The bar

A skill or a change to one stays only if it clears all three:

1. **A counted failure.** It starts from something that went wrong in a real session: what ran, what the agent did, what should have happened. Where I can, I count how often it happened. "It would be better if..." does not clear this.
2. **It beats no skill.** [skill-eval](https://github.com/robertmnyborg/skill-eval) runs the task with the skill loaded and without it. A skill that scores the same or worse loaded gets cut, however good it reads.
3. **Code does the deterministic part.** If a script can check it, a script checks it. The model handles judgment only.

## What gets closed

- Requests for a config option or a tweak that suits one workflow. Fork the repo or put it in your own `CLAUDE.md`.
- New skills whose behaviour composes from skills already here.
- Issues with no repro. One round of questions, then closed after 14 days with no reply.

## Filing an issue

One problem per issue, repro first, short enough to fit on one screen. Describe the failure, not a rewritten `SKILL.md`. File it on the repo that holds the skill; the [catalog README](./README.md) links each one.
