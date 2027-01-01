## Why

"Keeping the garden alive" can never be finished, so it passes the format's test for a terminus. But it is usually upkeep: the person does it for something else, such as *appreciating nature*. Nothing tells a harness to ask, so it can file the garden as the terminus, and the real reason is never recorded.

Recorded properly, the garden is an intention that serves the terminus, and watering the plants serves the garden. `unresolved` then lists the garden as `incomplete` for as long as it is held, because it has no duration or window and never will. The listing is meant to shrink as the person plans, and this entry can't. In the maintainer's workspace four unplaced intentions have neither field: two hold other intentions together, and two are things still to be planned.

Raised as #56.

## What Changes

- **A terminus is kept up for its own sake, and the specification says how to tell.** Beside "could it ever be done?" comes a second question: "what is it for?" If the person names something further, that is the terminus.
- **A harness asks before it drafts a terminus from upkeep.** It records the want as a desire and asks what it is for. The person's answer decides, and "for its own sake" makes it a terminus. This is guidance for harnesses: validation reports nothing, and a one-off want still needs no question.
- **`unresolved` leaves out an intention that only holds others together**: one with neither duration nor window, while an unretired intention serves it `in-order-to`. When nothing serves it any more, it is listed again.

No field, file or format version changes.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `intention`: a new requirement on telling upkeep from a terminus.
- `harness-tools`: what `unresolved` lists.

## Impact

- README: `INTENTION` (the serves graph), The resolution lifecycle, `intentions.md`, Design Principles, and the `unresolved` entry in Reference Tool Set.
- intentions-cli: `unresolved` in the CLI, MCP and HTTP API; the skill and server instructions; the **Termini** text in a generated `intentions.md`.
- intentions-bench: `rung/upkeep` already tests the first part. Its README says the class goes further than the specification, which stops being true.
- Existing workspaces need no migration. Some `unresolved` listings get shorter.
