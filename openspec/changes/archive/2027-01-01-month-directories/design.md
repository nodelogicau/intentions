## Context

DKF's sharding has two parts. Paths derive from the id's minting month. Months older than the previous one are sealed: they gain no files, so each has an index segment that is written once.

Sealing holds there because nothing that changes in an old file changes its index entry. Here an entry carries the projection version, `retired.kind` and outbound references, and objects are edited in place. In the maintainer's workspace, 41 of 117 retirements fell in a later month than the one the intention was minted in, and 14 of those were two or more months later, when DKF would have sealed the month.

## Goals / Non-Goals

**Goals:**
- No directory grows with the age of the workspace.
- A path can be computed from an id without reading anything.
- One migration to `intentions/0.3`.

**Non-Goals:**
- Loading less. Serves chains, clashes and termini cross months, so readers load every object.
- Splitting the index. It is about 200 KB for 612 objects, and shrinks with fewer instances.
- Archiving or removing old months.

## Decisions

**The minting month, in UTC.** The first 48 bits of a UUIDv7 are its minting instant. Alternatives: the window's month, which moves when the plan does and is missing on termini; or `timestamp`, which an edit changes. UTC and not `resolver.timezone`, so that changing the workspace's zone moves no file. An intention minted on the morning of 1 January in Melbourne is therefore filed under December.

**Every type, including small ones.** `availability/` may hold a dozen files. One rule with no exceptions is worth a few sparse directories, as DKF concluded.

**No sealing and no segments.** A segment would be rewritten by every late retirement, which removes its benefit and adds a second place for merge conflicts. Without sealing, the grace period, late-merge detection and clock-skew rules aren't needed either.

**No `legacy/` directory.** DKF has one for ids with no month. Identifiers here have always been UUIDv7, and all 612 in the maintainer's workspace are. An id from which no month derives is an error, and migration refuses it.

**A misplaced file is read and reported.** This differs from DKF, where a misplaced file isn't read. There, a missing claim is a gap in what is recalled. Here, a missing placement would let resolution offer an hour that is already taken. Where the same id appears at two paths, the one at its derived path is used and validation reports both.

**`migrate` finishes the job on a 0.3 workspace.** A branch cut before migration merges cleanly and leaves files at the old path. Running `migrate` again moves them. No new verb is needed, and nobody has to move files by hand.

**Files move unchanged.** Git then sees pure renames, and history follows each file.

## Risks / Trade-offs

- [A branch edits a file that migration moved] → Git's rename detection usually applies the edit at the new path. Where it doesn't, the merge conflicts or leaves two copies, which validation reports. Merging open branches before migrating avoids it.
- [Scripts that glob `intentions/*.yaml` find nothing] → Called out in Status. A 0.2 tool refuses the workspace by version and does not see it as empty.
- [The index still conflicts on most merges] → As today, and resolved by regeneration.

## Migration Plan

1. `derive-occurrences` lands first. This lands before any implementation writes `intentions/0.3` to a file.
2. Merge or close open branches on a workspace, and back it up if it isn't under version control.
3. Run `migrate`. Where pruning is asked for, it happens before the move.

Rollback is restoring the workspace from version control.

## Open Questions

None.
