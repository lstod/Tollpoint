# Gate-keeper brief

- Delegated by: <name>
- Gates: none
- Work items: <slug>
- Date: YYYY-MM-DD
- Max rounds: 3
- Commands: none

<name> delegates the gates listed above, for the work items listed above, to the `gate-keeper` agent, so the run does not stop for input on them. The agent's own instructions cover how it decides; this brief carries only what is specific to this run.

Nothing is delegated until every placeholder in the header is filled in and `Gates:` lists at least one of `1`, `2`, `3`, `rulings`. `Commands: read-only` lets the gate-keeper run commands that change nothing; leave it at `none` unless a gate needs one.

## Goal
What a good outcome looks like for this run, in one or two sentences. For example: "a build that answers the reviewer's question 3 honestly and completely, inside a one-day cap".

## Read first
Files the gate-keeper reads before the artifact, in order.

1. `.tollpoint/_brief.md`

## Read scope
Where the gate-keeper may read. Anything outside is off limits.

- This repository.

## Hard rules
Rules the gate-keeper cannot overrule, whatever the artifact or a critic argues.

- None stated.

## Round <n> (<work item or topic>), from YYYY-MM-DD
Optional. Add one section per later round of work. It names the work items it covers, what to read for them, and any extra hard rules. It wins over the rest of this brief for those items.
