# Agent Workflow Skills

Portable task-workflow skills for coding agents. They drive a task from an initial ramble through triage, planning, plan evaluation, implementation, and independent validation.

The skills are repo-agnostic: they contain the workflow, not project commands, paths, or stack details. Each consuming project records its own commands, layout, and conventions in its root `AGENTS.md`, and the skills read that file.

## Layout

```text
README.md               # this file
INSTALL.md              # one-time install and project setup checklist for an agent
skills/
  <skill-id>/
    SKILL.md            # skill entry point
```

Runtime skills live under `skills/`. Do not place setup docs in that directory.

## Skills

| Skill | Purpose |
| --- | --- |
| `task-orchestrator` | Entry point. Determines task state from artifacts and routes to the right stage skill. |
| `task-triage` | Investigates the actual problem, root cause, affected areas, and downstream impact. |
| `task-planning` | Turns triage findings into requirements and implementation plan artifacts. |
| `plan-evaluation` | Audits the plan before implementation. |
| `reuse-recon` | Binds the plan to existing code exemplars and flags genuinely new code. |
| `task-implementation` | Executes the implementation plan. |
| `implementation-validation` | Independent blind reviewer of the finished diff. |
| `frontend-ui` | Implements frontend UI with component reuse and design-system consistency. |
| `research-log` | Persists external research as dated, indexed Markdown in the task folder. |
| `writing-for-agents` | Reference for writing agent-consumed docs: context pointers, hierarchy, completion criteria, leading words, pruning. |

## Delegation

Skills stay harness-agnostic: they request a fresh agent context by capability, never by tool name. When the runtime can delegate, `task-orchestrator` runs investigation and review stages in fresh isolated agents and keeps gates and single-writer work in the parent. When it cannot, the stage runs inline and is marked `DEGRADED: single-context`.

## Install

Point an agent at this repo and ask it to install the skills into the project. The agent should follow `INSTALL.md`.

Manual install:

- **OpenCode:** put `skills/` at `<project>/.opencode/skills/` — either clone this repo as `<project>/.opencode`, or copy the skill folders into an existing `.opencode/skills/`.
- **Other agents (Claude Code, generic):** copy or link the skill folders into the agent's project skills directory (for example `.claude/skills/` or `.agents/skills/`).

Do not copy `README.md` or `INSTALL.md` into the skills directory.

After installing, complete the one-time project setup in `INSTALL.md` so the target project's `AGENTS.md` contains the commands and conventions the skills rely on.

### OpenCode path config

If this repo lives somewhere other than `<project>/.opencode`, add its `skills/` directory to the project's `opencode.json`:

```jsonc
{
  "skills": ["./path/to/skills-repo/skills"]
}
```

Relative paths resolve from the working directory OpenCode was started in. Project discovery also finds `.opencode/skills/` in the current directory and its ancestors automatically.

## Update

Pull the repo (`git pull`) or copy the new `skills/` contents over the installed skill folders. The target project's `AGENTS.md` belongs to the project — leave it untouched.

## Remove

Delete the installed skill folders from the target skills directory. If you added a `skills` path entry to the project's OpenCode or agent config, remove that entry too.
