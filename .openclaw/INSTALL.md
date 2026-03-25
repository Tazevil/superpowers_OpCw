# Installing Superpowers for OpenClaw

Enable Superpowers skills in OpenClaw via symlink — same pattern as Codex.

## Prerequisites

- Git
- OpenClaw installed and configured

## Installation

1. **Clone the superpowers repository:**
   ```bash
   git clone https://github.com/obra/superpowers.git ~/.openclaw/superpowers
   ```

2. **Create the skills symlink:**
   ```bash
   ln -s ~/.openclaw/superpowers/skills ~/.openclaw/workspace/skills/superpowers
   ```

3. **Verify:**
   ```bash
   ls ~/.openclaw/workspace/skills/superpowers/
   ```
   You should see the 14 skill folders.

## Platform Adaptation

OpenClaw uses different tool names than Claude Code. Skills have been adapted for OpenClaw in:
- `skills/using-superpowers/references/openclaw-tools.md` — full tool mapping
- `skills/using-superpowers/SKILL.md` — meta-skill updated for OpenClaw
- `skills/subagent-driven-development/SKILL.md` — Task tool → sessions_spawn
- `skills/dispatching-parallel-agents/SKILL.md` — Task tool → sessions_spawn

All other skills (11/14) are compatible without modification.

## How Skills Work in OpenClaw

Skills are loaded on demand via the `Read` tool:
```
Read ~/.openclaw/workspace/skills/<skill-name>/SKILL.md
```

The `using-superpowers` skill (meta-skill) is the only one that should be
active at all times — it orchestrates all other skills.

## Updating

```bash
cd ~/.openclaw/superpowers && git pull
```

Skills update instantly through the symlink.

## Uninstalling

```bash
rm ~/.openclaw/workspace/skills/superpowers
rm -rf ~/.openclaw/superpowers
```

## Tool Mapping Reference

| Skill references | OpenClaw equivalent |
|-----------------|---------------------|
| `Skill` tool | `Read` tool on SKILL.md |
| `TodoWrite` | Write to `notes/inbox/tasks.md` |
| `Task` tool | `sessions_spawn` (runtime="subagent") |
| `CLAUDE.md` | `AGENTS.md` / `SOUL.md` / `USER.md` |

## Notes

This OpenClaw adaptation was created by Silae (Taz's AI collaborator) on 2026-03-25.
It follows the same pattern as the Codex installation (clone + symlink).
Adaptation PR proposed to obra/superpowers: https://github.com/obra/superpowers
