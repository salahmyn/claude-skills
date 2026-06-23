# salahmyn-skills

A Claude Code plugin marketplace. Currently ships one skill.

## name-validation

Validate a proposed project, product, or brand name before you commit to it. It checks:

- exact prior art and same-scope competitors,
- similar / confusable names,
- trademark signals (a signal, not legal clearance),
- how distinctive vs. generic the name is,
- and, optionally, domain + social-handle availability.

It runs as a research skill — Claude searches the web and returns a Markdown verdict with a collision-risk rating and concrete next steps.

### Install

In Claude Code:

```
/plugin marketplace add salahmyn/claude-skills
/plugin install name-validation@salahmyn-skills
```

Claude loads the skill automatically when you're naming something or asking whether a name is taken.

### Use it

Just ask, for example:

- "Is 'Cadence' taken for a dev framework? I'm KSA-based."
- "Check the name 'Minaret' for a GCC B2B SaaS, and whether I can get the .com plus X/GitHub handles."

### Trust

This skill contains only instructions and reference docs — no credentials, and no code that runs on your machine. Review `plugins/name-validation/skills/name-validation/` before installing.

### License

MIT — see [LICENSE](LICENSE).
