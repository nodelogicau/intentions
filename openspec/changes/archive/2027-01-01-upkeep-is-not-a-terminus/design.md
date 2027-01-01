## Context

The specification gives one test for a terminus: whether its title could ever be done. That catches tasks. Upkeep passes it, because a garden is never finished either. The other half of the definition, "for its own sake", is stated as a principle but not as something to check.

The specification's own diagram of the serves graph has an intention that holds others together: "run the finance function well" sits between the board pack and *following through*. By the current rule it is `incomplete` in `unresolved` for good.

## Goals / Non-Goals

**Goals:**
- A harness finds out what upkeep is for before it writes a terminus.
- `unresolved` can reach zero honestly.

**Non-Goals:**
- Having validation judge a title. From "Keeping the garden alive" alone, nobody can tell whether the person gardens for its own sake.
- Asking the reason for every want. "Call the accountant" goes in the inbox with no question.
- A new kind, field or status for upkeep.

## Decisions

**The person's answer decides, not the subject matter.** Some people do garden for its own sake. The rule is therefore to ask, not to refuse. Where the person can't say, the desire stays as it is and the harness doesn't press.

**Record first, then ask.** The want goes in as a desire straight away, since a desire needs no reason, so nothing is lost if the question goes unanswered. Alternative: ask first and then write. That loses the want when the conversation moves on. A harness that already has the answer, or the commitment, can write the final form directly.

**Commitment and a firm terminus decide the rung, as they do for anything else.** Until both hold, upkeep is a desire, which may serve a draft terminus. After that it is an intention serving the terminus, and what is done for it serves it `in-order-to`. Only intentions can be served that way, so this is also what lets the watering point at the garden.

**SHOULD, and nothing in validation.** This matches the existing rule on how a terminus is titled. A tool can't see whether a question was asked.

**An upkeep already filed as a terminus is superseded by what it is for.** That is the existing rule for a practice found to serve a deeper one. What rested on it stays grounded, and the upkeep can be written again as an intention. No new mechanism is needed.

**`unresolved` tests three things: no duration, no window, and an unretired intention serving it `in-order-to`.** All are in the files already, so two implementations agree.

- *Either field present keeps it listed.* A duration or a window says the person means to place it.
- *A recurring intention counts as serving it.* Watering every day is what carries the garden.
- *The link is followed through supersession*, as the grounding walk does. Otherwise rewording the garden by supersession would put it back on the list.
- *It comes back when nothing serves it.* By then nothing is being done for it, which is worth showing.
- *An intention in a `serves` cycle stays listed.* Two that serve each other would otherwise hide each other.

Alternatives considered:

- *List it with its own status, such as `held`.* Nothing disappears, but the count never reaches zero, which is the complaint. `intention_list` already shows everything.
- *A field marking it as never to be placed.* Exact, but it changes the projection and so needs a format revision, and somebody has to remember to set it.
- *Leave out everything with neither field.* This would also hide the two in the maintainer's workspace that are still to be planned.

**No format version.** The listing is computed and writes nothing. The rule applies whatever the workspace's `format`.

## Risks / Trade-offs

- [An intention the person meant to plan drops off once something serves it] → What serves it is still listed until it is placed, and giving the end a duration or window brings it back. `resolve` on it still says what is missing.
- [Another intention's window is relative to one that is left out] → That intention is listed as `blocked` and names the target.
- [A harness asks too much] → The question applies only to keeping something up, and only where the person hasn't said what it is for.

## Migration Plan

None for workspaces. An implementation can adopt the two parts separately.

## Open Questions

None.
