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

## The brief is the setting

Delegation is on for a gate only when `$brief` exists and its header holds all three of:

- `- Delegated by: <name>`, the person handing over the decision;
- `- Gates: <list>`, any of `1`, `2`, `3`, `rulings`, comma-separated;
- `- Date: YYYY-MM-DD`, the day the delegation was written or last changed.

An optional `- Max rounds: <n>` sets how many `revise` rounds a delegated gate gets before it goes back to the person (default 3). A missing or empty field, or a gate not in `Gates:`, means that gate is not delegated. The skills that own the gates (`tollpoint-intent`, `tollpoint-spec`, `tollpoint-plan`) run this check themselves before each gate.

## Set up delegation

When the user asks to delegate gates:

1. **Ask, once**, in one message, for anything the request leaves open:
   - their name, as it should appear in `Delegated by:`;
   - which gates to delegate (suggest `1, 2, 3, rulings`);
   - the hard rules the gate-keeper can never overrule (for example: no paid API calls, never read `other-repo/`, a failed pre-registered bar is reported as failed, a one-day cap);
   - files to read before the artifact, and the read scope, if not just this repo;
   - the goal of the run, in a sentence.
2. **Never invent a hard rule.** Every hard rule traces to something the user said in this session or to a file they pointed at. With none given, the section holds `None stated.`.
3. **Write `$brief`** from the template at `templates/gatekeeper-brief.md` at the plugin root (`../../templates/gatekeeper-brief.md` from this file; with the local plugin folder install, `~/.cursor/plugins/local/tollpoint/templates/gatekeeper-brief.md`). Fill the header, remove the guidance lines, and keep every heading. Leave out the `## Round` section unless the user describes a round.
4. **If `$brief` already exists**, never overwrite it. Show what would change and update it in place: a new round goes in a new dated `## Round <n> (<topic>), from YYYY-MM-DD` section at the end; a change to `Gates:` or `Delegated by:` also updates `Date:`.
5. **Report**: the brief's path, the gates now delegated, the hard rules as written, and that each delegated gate will be decided by the gate-keeper and recorded as "decided by gate-keeper (delegated by <name>)".

## Turn off delegation

When the user asks to stop delegating, set `- Gates: none` and update `Date:`. Do not delete the brief unless the user asks for that explicitly. To stop delegating one gate, remove it from `Gates:`.

## Mid-run ruling

Use this during a build, when something needs a decision the spec and plan don't settle: a check failed, a pre-registered bar failed, a figure didn't reproduce, or two tasks conflict.

1. **Check delegation.** `Gates:` must list `rulings`. If it doesn't, put the question to the user in chat instead and stop here.
2. **Write the question down** before dispatching: a numbered list, each with lettered options and the evidence so far (file paths, command output, the failing check). Include the option you would take and why, as one option among the others, not as a recommendation.
3. **Dispatch `gate-keeper`** with: `ruling`, the work folder path, and the numbered questions. Do not summarize the spec or argue for an option beyond the evidence.
   - In Claude Code, dispatch it as `tollpoint:gate-keeper`; in Cursor, as `gate-keeper`.
   - If that fails, dispatch a generic subagent with: "Read `~/.cursor/plugins/local/tollpoint/agents/gate-keeper.md` and follow it exactly, for a ruling in `<work folder>`. Do not edit files." Record this as `gate-keeper (<harness>, stand-in)`.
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
- A brief that fails the header check delegates nothing. Say which check failed; do not fix the header on your own judgment.

## Done when

- Setup: `$brief` exists with a valid header, and the report lists the delegated gates and hard rules.
- Ruling: `rulings.md` holds the entry, its edits are applied, and the report gives the next step.
