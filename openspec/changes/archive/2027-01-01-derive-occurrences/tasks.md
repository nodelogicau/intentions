## 1. Declare v0.2

- [x] 1.1 With the maintainer's go-ahead, tag `v0.2` at the last commit before the 0.3 text and push the tag

## 2. Specs

- [x] 2.1 `openspec validate derive-occurrences --strict`: every MODIFIED header resolves and every requirement has a scenario

## 3. README

- [x] 3.1 The Approach and INTENTION: replace "generates fresh instances" and the Recurring intentions paragraph with derivation, materialisation and lapse; update the `occurrence` and `serves` rows
- [x] 3.2 Habit: a habit derives no occurrences; dormancy applies to materialised instances; habit is admitted, and in the projection, from 0.2 on
- [x] 3.3 Cadence: a recurring intention needs a start; availability keeps the open form
- [x] 3.4 Object model diagram and resolution lifecycle: replace the `generate` step with derivation, and show materialisation at selection
- [x] 3.5 Consistency: flags on derived occurrences, and acknowledgement materialises both sides
- [x] 3.6 Versioning: 0.3 changes no projection, hashes compare across 0.2 and 0.3, and 0.2 rules carry over
- [x] 3.7 Migration: 0.2 to 0.3, the refusal for an open start, opt-in pruning; File Layout: "nothing is ever deleted" names the one exception
- [x] 3.8 `intentions.yaml`: `format: intentions/0.3`, and the horizon described as shared with derivation
- [x] 3.9 Validation section: open start on a recurring intention, and the stranded instance at info level
- [x] 3.10 Reference Tool Set: add `occurrences`, confine `generate` to older workspaces, describe occurrence addresses, update `unresolved` and `migrate`
- [x] 3.11 Status: 0.2 declared at its tag, this text is the 0.3 draft, what 0.3 breaks, and that every reader upgrades before a shared workspace migrates
- [x] 3.12 Search the README for remaining uses of "generate", "instance" and "materialise" and check each against the specs

## 4. Site and example

- [x] 4.1 Confirm `docs/example` has no recurring intention with an open start, and note in `docs/README.md` that it stays at 0.2 until the CLI can migrate it

## 5. Close out

- [x] 5.1 Commit and open a pull request
- [x] 5.2 Open an issue on intentions-cli: derivation, occurrence addresses, materialise-on-write, no writes from `resolve`, `migrate` to 0.3 with opt-in pruning, and the skill text
- [x] 5.3 Open an issue on intentions-bench for its uses of `generate`; memory-workers has none, and its upgrade order is noted on the intentions-cli issue
- [x] 5.4 Hand over to `month-directories`, applied next, which lands before any implementation writes the version string (noted on the intentions-cli issue)
- [x] 5.5 Archive with sync
