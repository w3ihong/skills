# Install and First-Time Setup

Instructions for an agent installing these skills into a project. Follow the steps in order.

## 1. Identify the target

- Locate the target project root.
- Detect which agent tool(s) to install for. If unclear, ask the user.
- Project skills directory:

| Tool | Target path |
| --- | --- |
| OpenCode | `<project>/.opencode/skills/` |
| Claude Code | `<project>/.claude/skills/` |
| Other | the tool's project skills directory (`.agents/skills/` is a common convention) |

## 2. Install the skills

- Source is `skills/` in this repo: the directory of `<skill-id>/SKILL.md` folders.
- Copy each `<skill-id>/` folder, including any supporting files inside it, into the target skills directory.
- Preserve existing skills. If a skill ID already exists, compare it and ask before overwriting. Do not create duplicate skill IDs.
- Do not copy `README.md` or `INSTALL.md` into the skills directory.
- OpenCode options:
  - Clone this repo as `<project>/.opencode` so its `skills/` directory lands at `.opencode/skills/`.
  - Or copy the skill folders into an existing `<project>/.opencode/skills/`.
  - Or keep this repo elsewhere and add its `skills/` directory to the project's `opencode.json`:
    ```jsonc
    {
      "skills": ["./path/to/skills-repo/skills"]
    }
    ```
    Relative paths resolve from the working directory OpenCode was started in.
- Other agents: copy or symlink the skill folders into their project skills directory.

## 3. Configure the project (once)

Read the target repo before writing: root `AGENTS.md` (if present), `README.md`, package manifests, and config files.

Ensure the target project's root `AGENTS.md` records:

- **Where things go:** app code, docs, tests, and task docs if the workflow is used.
- **Verification commands:** exact commands to run verbatim (dev server, build, lint, typecheck, tests, watch mode, env-gated integration tests).
- **Environments:** local/staging safe actions vs production actions that need explicit approval.
- **Convention pointers:** links to design tokens, data-access rules, component patterns, and other convention sources; do not copy long docs.
- **Task docs:** location of active and completed task folders if the project uses the task workflow.

Rules:

- Record only facts verified from the repo or its manifest. Never invent commands, paths, or conventions.
- If a required command or convention cannot be determined, mark it as unknown or ask the user.
- Write project-specific information only to the target project. Never write project details into this skills repo.

If OpenCode is the target and the skills were not copied into `<project>/.opencode/skills/`, add the `skills` path entry to the project's `opencode.json` now.

## 4. Verify

- Each installed skill folder contains `SKILL.md` and any supporting files it references.
- No duplicate skill IDs exist across the target's skill sources.
- OpenCode: the file path resolves to `<project>/.opencode/skills/<skill-id>/SKILL.md` (or the configured `skills` path). Open a session and confirm the skill is listed or can be loaded by its exact ID.
- Other agents: confirm their skill discovery sees the installed folders or can load a skill by ID.

## 5. Report

Tell the user:

- Which skills were installed and where.
- What changed in the target project's `AGENTS.md` or config.
- How to update (`git pull` or recopy `skills/`) and how to remove.
- Any items that still need their input (unknown conventions, overwritten files, ID collisions).
