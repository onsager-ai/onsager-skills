# onsager-skills

Public skills bundle for the original Onsager workflow MCP server. Using these skills requires an MCP server that provides the tools they declare.

> **Cross-repo dev-process skills moved to [`onsager-ai/dev-skills`](https://github.com/onsager-ai/dev-skills).**
> `plan-dag`, `issue-spec`, `railway`, `ci-triage`, and other
> engineering-methodology skills live in that bundle and install globally:
> `npx skills add -g onsager-ai/dev-skills --skill '*' -a claude-code`.

## Install

In a Claude Code session (project-scope, drops symlinks into `./.claude/skills/`):

```bash
npx skills add onsager-ai/onsager-skills
```

To install only a subset:

```bash
npx skills add onsager-ai/onsager-skills --skill onsager-design-workflow
npx skills add onsager-ai/onsager-skills --skill 'onsager-*'
```

User-global install (`~/.claude/skills/`):

```bash
npx skills add -g onsager-ai/onsager-skills
```

## Skills

Each `SKILL.md` describes when to use the skill, which tools it expects, and how to call them. The tool names below come from the skill files' `allowed_tools` declarations.

| Skill | Triggers (sample) | Declared tools |
| --- | --- | --- |
| [`onsager-ftue-chat`](skills/onsager-ftue-chat/SKILL.md) | "I'm new to Onsager", "design my first workflow", "sketch a workflow for me", "draft an automation" | `propose_workflow_draft` |
| [`onsager-design-workflow`](skills/onsager-design-workflow/SKILL.md) | "design a workflow", "create an automation", "build a pipeline" | `propose_workflow`, `edit_workflow`, `list_workflows`, `schedule_workflow` |
| [`onsager-run-workflow`](skills/onsager-run-workflow/SKILL.md) | "run this workflow", "execute the pipeline", "trigger a run" | `run_workflow`, `list_workflows`, `list_runs`, `inspect_run` |
| [`onsager-triage-run`](skills/onsager-triage-run/SKILL.md) | "the run failed", "diagnose this", "why did it fail" | `inspect_run`, `get_stage_logs`, `propose_remediation`, `cancel_run` |
| [`onsager-explore-artifacts`](skills/onsager-explore-artifacts/SKILL.md) | "show me the artifacts", "what did this run produce" | `get_artifact`, `list_runs` |

### How the Onsager skills compose

The skill files describe a workflow from first draft through run triage:

0. **First touch** — sketch a workflow draft before there's a workspace to land it in (`onsager-ftue-chat`).
1. **Design** a workflow against a workspace (`onsager-design-workflow`).
2. **Run** it manually or wait for its trigger to fire (`onsager-run-workflow`).
3. **Explore** the artifacts a run produced (`onsager-explore-artifacts`).
4. **Triage** a run that failed or got stuck (`onsager-triage-run`).

## License

[MIT](LICENSE)
