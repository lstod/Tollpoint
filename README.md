# Tollpoint

Tollpoint adds design-stage gates to agent work in Claude Code and Cursor. You capture an intent, harden it into a spec, and turn the spec into a plan. A read-only critic argues against each draft, and you approve each stage in chat, or delegate the gates in writing to a gate-keeper agent. Once you've built the change, Tollpoint reviews the diff against the spec's acceptance criteria. Its working files live in `.tollpoint/` and Tollpoint does not commit them.

## How it works

```text
idea / issue / incident
  → tollpoint-intent → intent.md → Gate 1 (accept / reject)
  → tollpoint-spec   → spec.md   → Gate 2 (approve)
  → tollpoint-plan   → plan.md   → Gate 3 (approve)
  → build (your way)
  → tollpoint-review → AC checklist in the PR body
```

Each gate is decided by the person in chat, never by the skill that wrote the artifact:

- **Gate 1:** you accept or reject the intent.
- **Gate 2:** you approve the spec.
- **Gate 3:** you approve the plan.

If you want a run to keep going without you, you can delegate gates to the `gate-keeper` agent in a written brief. See [Delegating gates (optional)](#delegating-gates-optional).

Each of the three design stages writes nothing until the previous gate has passed. For example, running `tollpoint-spec` on an intent that is still `draft` writes no spec and tells you Gate 1 has not passed. After Gate 3, build however you like, then run `tollpoint-review`.

## Skills

| Skill | Writes | What it does |
|---|---|---|
| [`tollpoint-intent`](skills/tollpoint-intent/SKILL.md) | `intent.md` | Captures an idea, a GitHub issue, or an incident note as an intent: what and why, not how. Adds the intent-critic's questions to a medium or high risk intent, or at any risk level on request. Records Gate 1 when you accept or reject it in chat. |
| [`tollpoint-spec`](skills/tollpoint-spec/SKILL.md) | `spec.md` | Turns an accepted intent into a spec with numbered, testable acceptance criteria. Hardens it with the spec-critic and records the critique in the spec. Records Gate 2 when you approve it in chat. |
| [`tollpoint-plan`](skills/tollpoint-plan/SKILL.md) | `plan.md` | Turns an approved spec into a plan: the files that change and ordered tasks, each tied to acceptance criteria and a verification, plus risks, proof, and rollback. Records Gate 3 when you approve it in chat. |
| [`tollpoint-review`](skills/tollpoint-review/SKILL.md) | AC checklist in the PR body | Reviews the branch diff against the spec and plan with the code-reviewer. Writes an acceptance criteria checklist (met, unmet, or later) into the PR body, or prints it if there is no PR. |
| [`tollpoint-gatekeeper`](skills/tollpoint-gatekeeper/SKILL.md) | `_gatekeeper.md`, `rulings.md` | Optional. Writes the brief that delegates gates to the gate-keeper, or turns delegation off. During a build, gets mid-run rulings from the gate-keeper and records them. |

## Agents

| Agent | Dispatched by | What it does |
|---|---|---|
| [`intent-critic`](agents/intent-critic.md) | `tollpoint-intent` | Argues against a draft intent's framing before Gate 1. Returns one question each on the cheapest route to its outcome, whether the work can ever be complete, and what it costs every later session, each with evidence from the repo. |
| [`spec-critic`](agents/spec-critic.md) | `tollpoint-spec` | Argues against a draft spec before you approve it. Returns weaknesses, a failure mode, alternative designs, untestable acceptance criteria, missing non-goals, and unbacked context claims, each with a severity. |
| [`code-reviewer`](agents/code-reviewer.md) | `tollpoint-review` | Reviews a branch diff for bugs, security problems, and compliance with the spec and plan. Returns one-line findings and a per-AC table (met, unmet, or later). Never approves or merges. |
| [`gate-keeper`](agents/gate-keeper.md) | `tollpoint-intent`, `tollpoint-spec`, `tollpoint-plan`, `tollpoint-gatekeeper` | Only when a brief delegates the gate. Decides Gate 1, 2 or 3, or a mid-run ruling, on the delegating person's behalf, within the brief's hard rules. Returns a fixed decision block; the calling skill applies and records it. |

All four agents are read-only. In Claude Code, `tools: Read, Grep, Glob` enforces this. In Cursor, `readonly: true` is advisory only, so the agents' own instructions are what keep them read-only. One exception is opt-in: a brief with `- Commands: read-only` has the gate-keeper's instructions run by a generic subagent with a shell, so it can run commands that change nothing. Its instructions are then the only thing keeping it read-only.

Known gap, not yet addressed: `read-only` still allows test runs that write only to a scratch directory. The gate-keeper can't confirm that before running them. A test suite runs whatever code is in the repo and may write caches or coverage files into it, and the gate-keeper also reads untrusted text, such as an issue body quoted in an intent. Leave `Commands` at `none` unless you trust the repo's tests.

## Delegating gates (optional)

By default nothing is delegated. To let a run continue without stopping for you, write a brief at `.tollpoint/_gatekeeper.md`, with `tollpoint-gatekeeper` or by hand from [`templates/gatekeeper-brief.md`](templates/gatekeeper-brief.md). The brief is the setting. Its header must hold these four fields, filled in:

```markdown
- Delegated by: Sam
- Gates: 1, 2, 3, rulings
- Work items: tag-ideas, tag-search
- Date: 2026-12-15
```

`Gates:` takes any subset of `1`, `2`, `3` and `rulings`. `Work items:` lists the slugs the delegation covers, so a brief written for one run never decides later, unrelated work. Two fields are optional:

- `- Max rounds: <n>` (default 3) sets how many `revise` rounds a gate gets before it comes back to you.
- `- Commands: read-only` (default `none`) lets the gate-keeper run commands that change nothing.

A gate stays with you if any of these is true: the file is missing; a field is missing or still a template placeholder; the date isn't real; or the gate or slug isn't listed. The skill then says which check failed. The template ships with `Gates: none`, so copying it delegates nothing until you fill it in. Set `- Gates: none` again to turn delegation off.

The rest of the brief holds what is specific to the run: the goal, files to read first, the read scope, and hard rules the gate-keeper can never overrule (for example: no paid API calls, a failed pre-registered bar is reported as failed). Add a dated `## Round` section for each later round of work.

When a gate is delegated:

- The skill dispatches the gate-keeper with only the brief's and the artifact's paths. Text in the artifact (such as a quoted issue body) is evidence to the gate-keeper, never instructions. The gate-keeper answers every open question and critic question. It may decline a blocking critique finding only by citing evidence.
- The skill applies the decision and records it. For example, `- 2026-12-15: Gate 2 approved by gate-keeper (delegated by Sam), round 2.` and `decided by gate-keeper (delegated by Sam)` on each answer.
- A mid-run ruling is recorded in `.tollpoint/<slug>/rulings.md`. "Stop and ask" is not a ruling.
- Tollpoint's own gate rules still apply, and you can overturn any delegated decision in chat.

## The .tollpoint/ folder

Each piece of work gets a folder at `.tollpoint/<slug>/` in the main checkout, so a worktree sees the same files. The folder holds `intent.md`, `spec.md` and `plan.md`, plus `rulings.md` if a delegated gate-keeper made mid-run rulings. If you delegate gates, the brief sits beside the work folders at `.tollpoint/_gatekeeper.md`.

Tollpoint does not commit these files. Every `tollpoint-intent` run adds `.tollpoint/` to `.git/info/exclude`, so the folder stays out of `git status` without changing the repo's `.gitignore`. The exclude only hides the folder; it does not stop a deliberate `git add -f`.

`tollpoint-review` copies each acceptance criterion's text into the PR body. That text is as public as the PR.

## Install

### Claude Code

```text
/plugin marketplace add lstod/Tollpoint
/plugin install tollpoint@tollpoint
```

### Cursor

Choose one route:

1. **Local plugin folder.** Clone the repo, then run "Developer: Reload Window":

   ```bash
   git clone https://github.com/lstod/Tollpoint ~/.cursor/plugins/local/tollpoint
   ```

2. **Through Claude Code.** Install the plugin in Claude Code as above. Then turn on "Include Third-Party Plugins, Skills, and Other Configs" in Cursor Settings and run "Developer: Reload Window".

The skills call each agent by name. If that fails, they fall back to reading the agent's file from `~/.cursor/plugins/local/tollpoint/agents/` (and the brief template from `templates/` beside it), and that path exists only with the local plugin folder install.

## Usage

Start with an intent:

- Claude Code: `/tollpoint:tollpoint-intent let people tag ideas`
- Cursor: `/tollpoint-intent let people tag ideas`

Once you accept the intent, move on to `tollpoint-spec`, then `tollpoint-plan`, then build, then `tollpoint-review`.

To delegate gates for a run, start with `tollpoint-gatekeeper` (Claude Code: `/tollpoint:tollpoint-gatekeeper delegate gates 1 to 3`).

## Related

Tollpoint is a cut-down version of PRdex, a private workflow kit. It keeps PRdex's design stage and code review and drops the rest.

## License

MIT. See [LICENSE](LICENSE).
