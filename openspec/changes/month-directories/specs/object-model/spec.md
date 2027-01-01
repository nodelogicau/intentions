## ADDED Requirements

### Requirement: A misplaced file is reported and still read

Under `intentions/0.3`, an object file anywhere under a type directory other than at the path its id derives SHALL be a validation error naming the file, its derived path and `migrate` as the fix. Readers SHALL still read it, so that a plan is not hidden from resolution or consistency. Where one id has files at two paths, validation SHALL report an error naming both, and readers SHALL use the one at the derived path, or refuse to read the workspace where neither is. An object whose id is not a UUIDv7 SHALL be a validation error.

#### Scenario: File at the old path
- **WHEN** a merge leaves a placed intention at `intentions/<id>.yaml` in a 0.3 workspace
- **THEN** validation exits non-zero naming it and `migrate`, and resolution still treats its placement as occupying time

#### Scenario: Two copies
- **WHEN** a merge leaves one id at both `intentions/<id>.yaml` and its month path
- **THEN** validation reports an error naming both, and tools use the one at the month path

## MODIFIED Requirements

### Requirement: File-per-object YAML storage

Each object SHALL be stored as exactly one YAML file, in a directory named for its object type, under a workspace root identified by an `intentions.yaml` configuration file. A file SHALL contain only the object it names.

Under `intentions/0.3` the file SHALL be at `<type>/<YYYY-MM>/<id>.yaml`, where `<type>` is `desires`, `intentions`, `availability`, `commitments` or `resolutions` and `<YYYY-MM>` is the calendar month, in UTC, of the instant in the first 48 bits of the id's UUIDv7. The rule SHALL be the same for every type. The path SHALL be derived from the id and nothing else, so no edit to an object moves its file. No month SHALL be closed to new files or to edits. Under `intentions/0.1` and `intentions/0.2` the file is at `<type>/<id>.yaml`. A reader SHALL choose the layout by the declared `format`, never by looking at the directories.

#### Scenario: Object written
- **WHEN** an intention is created in a 0.3 workspace with an id minted on 2026-09-05 UTC
- **THEN** one file `intentions/2026-09/<id>.yaml` is written under the workspace root and no other file is modified except a derived index

#### Scenario: Workspace located
- **WHEN** a tool is invoked in a directory
- **THEN** it uses the nearest ancestor directory containing `intentions.yaml` as the workspace root, and fails with a distinct exit code if none exists

#### Scenario: Month is UTC
- **WHEN** an intention is minted at 08:00 on 2027-01-01 in Melbourne, which is 21:00 on 2026-12-31 UTC
- **THEN** its file is under `intentions/2026-12/`

#### Scenario: An old object is edited
- **WHEN** an intention minted in 2026-09 is retired in 2027-01
- **THEN** the file under `intentions/2026-09/` is edited in place and nothing moves

### Requirement: Migration from intentions/0.2

A workspace SHALL move from `intentions/0.2` to `intentions/0.3` only by an explicit `migrate` operation, the person's act. Until then a 0.3 reader SHALL read and write it under the 0.2 rules for file layout, instance generation and the cadence seed. `intentions/0.3` changes no projection: no version SHALL change, and versions computed under either SHALL be comparable. A rule this specification states as holding under `intentions/0.2` SHALL hold under `intentions/0.3` unless it says otherwise. A 0.1 workspace SHALL satisfy the migration from `intentions/0.1` first; an implementation MAY perform both in one act.

Migration SHALL move each object's file to the path its id derives (see File-per-object YAML storage), rewrite `format` and regenerate the index, and by default SHALL change nothing else. A moved file's content SHALL be unchanged. It SHALL refuse, writing nothing, while any unretired recurring intention has a calendar anchor open at the start, any id yields no month, or any target path holds a file with different content, naming each.

Run on a workspace already at `intentions/0.3`, `migrate` SHALL move any misplaced file to its derived path and regenerate the index, and SHALL do nothing where there is none.

When the person asks for it, and only then, migration SHALL also delete each instance that says nothing beyond its rule: one that is unretired, has no `placement`, `external` or acknowledgement, is referred to by no other object, whose `occurrence` its unretired recurring intention yields, and whose every field other than `id`, `version`, `source` and `timestamp` equals the derived occurrence's. Deletion SHALL precede the move. It SHALL list those instances before deleting them, SHALL say when the workspace is not under version control, and SHALL report how many instances it kept. No other operation SHALL delete an object's file.

#### Scenario: Default migration
- **WHEN** a 0.2 workspace with 405 untouched instances is migrated without asking for deletion
- **THEN** every object's file is at its month path with its content unchanged, only `format` and the index are rewritten, and every instance remains

#### Scenario: Untouched instances removed on request
- **WHEN** the same workspace is migrated with deletion asked for
- **THEN** the untouched instances are listed and deleted, every retired, placed, acknowledged, edited or referenced instance remains, and validation reports no dangling reference

#### Scenario: Open start
- **WHEN** a 0.2 workspace holds a recurring intention with `window.calendar: ../2026-12`
- **THEN** migration is refused, naming it and a start date as the fix

#### Scenario: Acknowledgements survive
- **WHEN** a 0.2 workspace with a suppressed flag between two files is migrated
- **THEN** the acknowledgement has not lapsed

#### Scenario: Late branch
- **WHEN** a branch cut before migration is merged and adds `intentions/<id>.yaml` to a 0.3 workspace, and `migrate` is run
- **THEN** the file is moved to its month directory unchanged and the index is regenerated
