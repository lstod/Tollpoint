---
name: tollpoint-gatekeeper
description: Sets up optional gate delegation by writing the brief at .tollpoint/_gatekeeper.md, turns it off, and gets mid-run rulings from the gate-keeper agent, recording them in .tollpoint/<slug>/rulings.md. Use when the user says delegate the gates, set up the gate-keeper, write the gate-keeper brief, turn off delegation, or a build hits a question that needs a ruling while rulings are delegated.
---

# tollpoint-gatekeeper

Optional. By default every Tollpoint gate belongs to the person in the chat. This skill lets that person hand Gates 1, 2 and 3, and mid-run rulings, to the read-only `gate-keeper` agent, by writing down who delegates what and under which hard rules. It also asks the gate-keeper for mid-run rulings during a build. Nothing here is committed.

## Work folder

```bash
common="$(git rev-parse --path-format=absolute --git-common-dir)"
root="$(dirname "$common")"
brief="$root/.tollpoint/_gatekeeper.md"
```

Make sure `.tollpoint/` is ignored locally, as `tollpoint-intent` does:

```bash
mkdir -p "$common/info" "$root/.tollpoint"
grep -qxF '.tollpoint/' "$common/info/exclude" 2>/dev/null || echo '.tollpoint/' >> "$common/info/exclude"
```

## Delegation check

The brief is the setting. `tollpoint-intent`, `tollpoint-spec` and `tollpoint-plan` run this check before each gate, and this skill runs it before each ruling. A gate (`1`, `2`, `3`, or `rulings`) is delegated for work item `<slug>` only when every one of these holds:

1. `$brief` exists.
2. `- Delegated by:` holds a name: the person handing over the decision.
3. `- Gates:` lists the gate (comma-separated, any of `1`, `2`, `3`, `rulings`).
4. `- Work items:` lists `<slug>` (comma-separated slugs). A brief covers only the work items it names, so it never decides later, unrelated work.
5. `- Date:` is a real calendar date, `YYYY-MM-DD`, not in the future.
6. No header value is still a template placeholder: nothing containing `<...>` or `YYYY`.

Two header fields are optional:

- `- Max rounds: <n>`, a positive whole number: how many `revise` rounds a delegated gate gets before it goes back to the person (default 3).
- `- Commands: none | read-only` (default `none`): whether the gate-keeper may run read-only commands (see "Dispatch").

If any check fails, the gate is not delegated and stays with the person. When the brief exists but fails, the report names the check that failed. Never fix the header on your own judgment.

## Dispatch

`<agent file>` is `agents/gate-keeper.md` at the plugin root (`../../agents/gate-keeper.md` from this file), as an absolute path; with the local plugin folder install it is `~/.cursor/plugins/local/tollpoint/agents/gate-keeper.md`. Pass the brief's path, what to decide, the artifact's path (or the ruling's questions), and the round number. Pass nothing else: no summary, no view of your own.

- **`Commands: none` (the default).** Dispatch the read-only agent: `tollpoint:gate-keeper` in Claude Code, `gate-keeper` in Cursor. If that fails, dispatch a generic read-only subagent with: "Read `<agent file>` and follow it exactly for `<gate>` on `<path>`, brief `<brief>`, round `<n>`. Do not edit files or run commands." Record this as `stand-in`.
- **`Commands: read-only`.** The named agent has no shell, so dispatch a generic subagent that can run commands, with: "Read `<agent file>` and follow it exactly for `<gate>` on `<path>`, brief `<brief>`, round `<n>`. The brief allows read-only commands. Do not edit files, and run nothing that changes state." Record this as `commands`.

Where a gate's record line shows `[, stand-in]`, write `, stand-in` or `, commands` for those dispatches, and nothing for the named agent.

## Set up delegation

When the user asks to delegate gates:

1. **Ask, once**, in one message, for anything the request leaves open:
   - their name, as it should appear in `Delegated by:`;
   - which gates to delegate (suggest `1, 2, 3, rulings`);
   - which work items (slugs) the delegation covers;
   - whether the gate-keeper may run read-only commands (default: no);
   - the hard rules the gate-keeper can never overrule (for example: no paid API calls, never read `other-repo/`, a failed pre-registered bar is reported as failed, a one-day cap);
   - files to read before the artifact, and the read scope, if not just this repo;
   - the goal of the run, in a sentence.
2. **Never invent a hard rule.** Every hard rule traces to something the user said in this session or to a file they pointed at. With none given, the section holds `None stated.`.
3. **Write `$brief`** from the template at `templates/gatekeeper-brief.md` at the plugin root (`../../templates/gatekeeper-brief.md` from this file; with the local plugin folder install, `~/.cursor/plugins/local/tollpoint/templates/gatekeeper-brief.md`). Fill the header, remove the guidance lines, and keep every heading. Leave out the `## Round` section unless the user describes a round.
4. **If `$brief` already exists**, never overwrite it. Show what would change and update it in place: a new round goes in a new dated `## Round <n> (<topic>), from YYYY-MM-DD` section at the end; a change to `Delegated by:`, `Gates:`, `Work items:` or `Commands:` also updates `Date:`.
5. **Report**: the brief's path, the gates and work items now delegated, whether commands are allowed, the hard rules as written, and that each delegated gate will be decided by the gate-keeper and recorded as "decided by gate-keeper (delegated by <name>)".

## Turn off delegation

When the user asks to stop delegating, set `- Gates: none` and update `Date:`. Do not delete the brief unless the user asks for that explicitly. To stop delegating one gate, remove it from `Gates:`.

## Mid-run ruling

Use this during a build, when something needs a decision the spec and plan don't settle: a check failed, a pre-registered bar failed, a figure didn't reproduce, or two tasks conflict.

1. **Check delegation** ("Delegation check") for `rulings` and the work item's slug. If it fails, put the question to the user in chat instead and stop here.
2. **Write the question down** before dispatching: a numbered list, each with lettered options and the evidence so far (file paths, command output, the failing check). Include the option you would take and why, as one option among the others, not as a recommendation.
3. **Dispatch the gate-keeper** as "Dispatch" says, with `ruling`, the brief's path, the work folder path, and the numbered questions. Do not summarize the spec or argue for an option beyond the evidence.
4. **If it returns `DECISION: not delegated`**, put the question to the user in chat.
5. **Record it** in `.tollpoint/<slug>/rulings.md` (create it with `# Rulings: <slug>` as line 1), appending:

   ```markdown
   ## R<n> (YYYY-MM-DD): <short title>

   - Decided by: gate-keeper (delegated by <name>)[, stand-in]
   - Questions: <one line each, with the options>

   <the decision block, verbatim>

   - Applied: <the spec or plan text changed, or "none">
   ```

   Number `R1..n` with no gaps.
6. **Apply it.** Make the spec and plan edits the ruling requires, following those skills' revision rules. A ruling that changes an acceptance criterion, the Format or the Non-goals sends the spec back to `Status: draft`, and Gate 2 is decided again (by the gate-keeper if `2` is delegated). Other edits get a Revision log line that cites `rulings.md R<n>`.
7. **Report**: the ruling, what changed and where, and the next step it names.

## Rules

- The gate-keeper decides; this skill never decides a gate or a ruling itself, and never rewrites the gate-keeper's decision block.
- "Stop and ask" is not a ruling. If the gate-keeper returns one anyway, put the question to the user.
- A brief that fails the delegation check delegates nothing. Say which check failed; do not fix the header on your own judgment.

## Done when

- Setup: `$brief` exists with a valid header, and the report lists the delegated gates and hard rules.
- Ruling: `rulings.md` holds the entry, its edits are applied, and the report gives the next step.
