## Why

`generate` writes a file for every occurrence of every recurring intention in the horizon, and so does resolution before it ranks. Almost none of those files say anything. In the maintainer's workspace on 2027-01-01, 461 of 569 intentions were instances, and 405 of the 461 had never been placed, retired, acknowledged or referred to; their title, duration, activity and location all matched the recurring intention they came from. `unresolved`, the inventory of what a person still carries without a plan, listed 422 items, 375 of them instances whose window had passed.

An occurrence nobody has said anything about is already stated by the rule. The format takes this view of recurring availability: one object, re-evaluated at resolution time, with no instances.

## What Changes

- **Occurrences are derived.** Under `intentions/0.3`, an occurrence of a recurring intention is computed from its cadence on every read. It has no file and no id, and is addressed by its recurring intention and its `occurrence`. Resolution, `unresolved` and consistency treat it as they treat an unplaced instance today.
- **An instance is written only when someone says something about it.** Placing, retiring, editing, firming, acknowledging, or referring to an occurrence writes it as an ordinary INTENTION with `instance-of` and `occurrence`, in the same act. From then on it stands in for the derived one.
- **Reads never write.** Resolution no longer creates instances. **BREAKING**: `generate` applies only to 0.1 and 0.2 workspaces. A new read-only `occurrences` tool lists what the rule yields.
- **A lapsed occurrence leaves no record.** Once its window has passed, an untouched occurrence drops out of view. The format claims neither that it was done nor that it was missed. A past one can still be retired as `fulfilled` or `abandoned`, which writes it.
- **BREAKING: a recurring intention needs a start.** A `cadence` on an intention whose calendar anchor is open at the start (`../X`) is an error under 0.3, because its occurrences would depend on when they were asked for.
- **BREAKING: the format version becomes `intentions/0.3`.** No projection changes, so no hash moves and no acknowledgement lapses. Migration can, only when asked, remove instance files that say nothing beyond the rule.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `intention`: derivation, materialisation and lapse are new requirements. Recurring intentions, instance generation and habit change to match.
- `resolution`: resolution accepts a derived occurrence and writes nothing; selection materialises it.
- `consistency`: flags cover derived occurrences, and acknowledging one materialises it.
- `harness-tools`: `occurrences` joins the reference set, `generate` is confined to older workspaces, tools accept an occurrence address, and `unresolved` includes derived occurrences.
- `object-model`: the format version, migration from 0.2, the one admitted deletion, validation findings, and wording on instances and the horizon.
- `temporal-primitives`: the cadence seed for a recurring intention.

## Impact

- README: The Approach, INTENTION (recurring, habit), Cadence, the resolution lifecycle, Consistency, Versioning and Migration, File Layout, Validation, Status, and the Reference Tool Set.
- `docs/example`: no recurring intentions depend on generated files; it stays at 0.2 until the CLI can migrate it.
- intentions-cli: derivation in place of `generate`, occurrence addresses on every verb that takes an intention id, `migrate` to 0.3, and the skill text.
- memory-workers and intentions-bench: anything that calls `generate` or counts instance files.
- Every reader of a shared workspace must support 0.3 before it is migrated. Older readers refuse it by version.
- Month directories are a separate change, meant to land in 0.3 as well so that a workspace migrates once.
