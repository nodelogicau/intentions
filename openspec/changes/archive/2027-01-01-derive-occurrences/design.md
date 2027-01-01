## Context

Instances are written eagerly so that "flags and acknowledgements have something to attach to". Flags are recomputed and never stored, so only an acknowledgement needs a file, and only when it is made. The same holds for a placement, a retirement, or an edit.

Eager writing has costs beyond file count. Ending an arrangement leaves every future instance to be retired by hand: in the maintainer's workspace, stopping one medication took 32 retirements, and 4 more instances were retired only because their window had passed. Editing the recurring intention doesn't reach instances already written. Resolution, described as a function, writes to disk.

`habit-needs-no-plan` considered computed-but-unwritten instances and set them aside because they broke the rule that instances are written. This change revisits that rule.

## Goals / Non-Goals

**Goals:**
- A file exists for an occurrence only if someone said something about it.
- Reads write nothing.
- What a person can do to an occurrence doesn't change.
- No version hash moves, and no acknowledgement lapses.

**Non-Goals:**
- Recording what happened. Whether an untouched walk was taken is an episode, not an intention.
- Month directories. That is a separate change for the same format version.
- Grouping `unresolved` by recurring intention. An implementation may present it that way.
- Changing recurring availability, which already has no instances.

## Decisions

**The key is `(recurring intention, occurrence)`.** It is already the key generation is idempotent on. Tools address an occurrence as `<recurring id>@<occurrence>`, for example `int_…@2027-01-16`. The address is a tool parameter only and never appears in a file. Alternative: a deterministic id hashed from the key. Rejected, because identifiers are UUIDv7 and time-ordered, and an id for something with no file would be a reference that validation can't resolve.

**Materialising is part of the act, not an act of its own.** The instance is written by the write that needed it, with that write's `source` and `timestamp`. If the act is refused, nothing is written. There is no `materialise` verb: one would bring back files that say nothing.

**A materialised instance is a full copy, not a sparse override.** It takes the recurring intention's fields at that moment, as generation does today, so each file can be read on its own and the projection is unchanged. The cost is that later edits to the recurring intention don't reach it. That is right for a placed or retired occurrence, which someone settled as it stood.

**Any instance suppresses its occurrence, retired or not.** That is how a skip stays skipped. Moving an occasion works the same way: Saturday's shop edited to a Sunday window keeps `occurrence: <Saturday>`, so Saturday isn't derived again.

**The derived range is by window, not by day.** An occurrence is in view while its window ends after `now` and starts before `now` plus the horizon. A 23:00/00:30 window belongs to the day it starts, and is still open at ten past midnight. Cutting off at the calendar day would drop it.

**Lapse leaves nothing.** Alternatives: write a `lapsed` retirement, or keep listing past occurrences. The first is a background write and records a judgement nobody made. The second is the noise being removed. Asked for a past range, `occurrences` computes what today's rule gives, which is not a record of what the rule said then.

**A recurring intention needs a start.** With an open lower bound the seed is the caller's horizon, so `INTERVAL=2` or `FREQ=MONTHLY` gives different days on different days. That was tolerable while the first `generate` fixed the answer in files. Falling back to the id's minting date was considered and rejected, because it hides a planning fact in an identifier. Availability keeps the open form, since nothing there is keyed by occurrence.

**Changing the rule can strand an instance, and the format only says so.** If this Saturday is placed and the rule moves to Sunday, both stand. Validation reports the instance at info level. Removing it would undo something the person decided.

**`intentions/0.3`, with no projection change.** A 0.2 reader would understand the files, but its next resolve would write instances for every occurrence in the horizon. The version makes it refuse. Because projections are identical, a stored `counterpart_version` is comparable across 0.2 and 0.3. Every rule stated as holding under 0.2 holds under 0.3.

**Pruning is opt-in and narrow.** Migration keeps every file by default. When asked, it deletes instances that say nothing: unretired, unplaced, unacknowledged, unreferenced, and equal to what the rule derives. This is the only deletion the format admits. It is acceptable because what is removed can be computed. It is limited to migration so that deletion doesn't become an ordinary verb. Retiring them instead would leave the files in place and write hundreds of misleading `abandoned` records.

**Duplicates from two branches stay an error.** Both branches may materialise the same occurrence under different ids. Validation already reports duplicate active instances, and the person retires one. If one is retired and the other active, the active one stands.

## Risks / Trade-offs

- [Someone relied on files to see what slid] → The `occurrences` listing over a past range shows what today's rule gives with no instance behind it. A durable answer needs episodes.
- [Editing a recurring intention changes every untouched occurrence at once] → Intended, and it is what people expect of "make it 45 minutes from now on". A different arrangement from a date is a new recurring intention superseding the old.
- [Pruning in a workspace that isn't under version control can't be undone] → `migrate` lists what it would remove before removing it, and says when the workspace is not in a git work tree.
- [Derivation runs on every read] → The maintainer's nine recurring intentions over four weeks give fewer than 200 occurrences. Loading 569 files already takes under 0.1s.
- [Three tools have to move together] → The version refusal makes a laggard fail loudly. Upgrade every reader first, then migrate.

## Migration Plan

1. Tag `v0.2` at the last commit before this text, as `v0.1` was.
2. Land this text, then the month directories change, before any implementation writes `intentions/0.3` to a file.
3. intentions-cli reads 0.1, 0.2 and 0.3, and migrates 0.2 to 0.3.
4. Upgrade the MCP server and any other reader of a shared workspace.
5. Back up, then run `migrate`, with pruning if wanted.

Rollback: restore the workspace from version control. There is no downgrade verb. Without pruning, a migrated workspace differs from its 0.2 form only in `format`, the index and, once `month-directories` lands, where its files sit.

## Open Questions

None. Month directories are proposed for the same version in `month-directories`, which is archived after this change.
