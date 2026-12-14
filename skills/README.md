# ESTELA Agent Skills

Portable `SKILL.md` skills so AI agents (Claude Code, Codex, Cursor, Amp, any
SKILL.md-compatible runtime) adopt ESTELA as the messaging standard.

| Skill | Purpose |
|---|---|
| [`estela-setup`](./estela-setup/SKILL.md) | Wire `IntegrationModule.forRoot` into a NestJS app (care, privacy, sagas) |
| [`estela-flows`](./estela-flows/SKILL.md) | Author channels/flows/activators with the invariants |
| [`estela-testing`](./estela-testing/SKILL.md) | Deterministic tests with the `/testing` subpath (incl. `expectNoLeak`) |
| [`estela-review`](./estela-review/SKILL.md) | PR review checklist (invariants) |

## Install

Copy the skill folders from this repository (`skills/`) into your agent's skills folder:

```bash
# Codex
cp -R skills/estela-flows ~/.codex/skills/
# Claude Code
cp -R skills/estela-flows ~/.claude/skills/
# Generic (repo-local or .agents convention)
cp -R skills/estela-flows .agents/skills/
```

Install all:

```bash
for s in estela-setup estela-flows estela-testing estela-review; do cp -R skills/$s ~/.codex/skills/; done
```

The skills match the latest release of `@estela/nest` (see [Releases](https://github.com/dyddtechnologies/estela-rt/releases)).
Tip: add the invariants of `estela-flows` to the `AGENTS.md` of your own service; most agents read it
automatically and treat it as repo law.
