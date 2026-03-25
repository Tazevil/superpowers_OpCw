# OpenClaw Tool Mapping

Skills use Claude Code tool names. When you encounter these in a skill, use the OpenClaw equivalent:

| Skill references | OpenClaw equivalent |
|-----------------|---------------------|
| `Skill` tool (load a skill) | Read the SKILL.md file with the `Read` tool from `~/.openclaw/workspace/skills/<name>/SKILL.md` |
| `TodoWrite` (task tracking) | Write a checklist to `notes/inbox/tasks.md` or use SESSION-STATE.md |
| `Task` tool (dispatch subagent) | `sessions_spawn` with `runtime="subagent"` |
| `Read` tool | `Read` tool (identical) |
| `Write` tool | `Write` tool (identical) |
| `Edit` tool | `Edit` tool (identical) |
| `Bash` / shell execution | `exec` tool |
| `WebFetch` | `web_fetch` tool |
| `WebSearch` | `web_search` tool (requires BRAVE_API_KEY) |

## Skill Discovery in OpenClaw

OpenClaw loads skills from `~/.openclaw/workspace/skills/`. Each skill is a folder with a `SKILL.md`.

When a skill references `Skill tool`:
1. Use the `Read` tool to load `~/.openclaw/workspace/skills/<skill-name>/SKILL.md`
2. Follow its instructions directly

## Subagent Dispatch (Task tool → sessions_spawn)

When a skill says "Dispatch X subagent using Task tool":

```
sessions_spawn(
  task="<full prompt from the skill's prompt template>",
  runtime="subagent",
  label="<task name>"
)
```

Key differences:
- OpenClaw subagents are async (push-based completion)
- After spawning, yield and wait for the completion event
- Multiple subagents can be spawned in parallel (awaited together)

## Config File Priority

When skills mention `CLAUDE.md` or `GEMINI.md`, the OpenClaw equivalent is:

1. `AGENTS.md` — operating rules and WAL protocol
2. `SOUL.md` — identity and principles  
3. `USER.md` — Taz's profile and preferences

User instructions in these files always take precedence over skill instructions.

## Platforms Without Equivalents

| Claude Code feature | OpenClaw status |
|--------------------|-----------------|
| Visual Companion (browser) | Not available |
| Native `Skill` tool | Use `Read` tool instead |
| Plan mode / EnterPlanMode | Not applicable |
