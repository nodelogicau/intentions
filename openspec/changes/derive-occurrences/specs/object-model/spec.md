## ADDED Requirements

### Requirement: Migration from intentions/0.2

A workspace SHALL move from `intentions/0.2` to `intentions/0.3` only by an explicit `migrate` operation, the person's act. Until then a 0.3 reader SHALL read and write it under the 0.2 rules for instance generation and the cadence seed. `intentions/0.3` changes no projection: no version SHALL change, and versions computed under either SHALL be comparable. A rule this specification states as holding under `intentions/0.2` SHALL hold under `intentions/0.3` unless it says otherwise. A 0.1 workspace SHALL satisfy the migration from `intentions/0.1` first; an implementation MAY perform both in one act.

Migration SHALL rewrite `format` and regenerate the index, and by default SHALL change nothing else. It SHALL refuse while any unretired recurring intention has a calendar anchor open at the start, naming each.

When the person asks for it, and only then, migration SHALL also delete each instance that says nothing beyond its rule: one that is unretired, has no `placement`, `external` or acknowledgement, is referred to by no other object, whose `occurrence` its unretired recurring intention yields, and whose every field other than `id`, `version`, `source` and `timestamp` equals the derived occurrence's. It SHALL list those instances before deleting them, SHALL say when the workspace is not under version control, and SHALL report how many instances it kept. No other operation SHALL delete an object's file.

#### Scenario: Default migration
- **WHEN** a 0.2 workspace with 405 untouched instances is migrated without asking for deletion
- **THEN** only `format` and the index change, and every instance remains

#### Scenario: Untouched instances removed on request
- **WHEN** the same workspace is migrated with deletion asked for
- **THEN** the untouched instances are listed and deleted, every retired, placed, acknowledged, edited or referenced instance remains, and validation reports no dangling reference

#### Scenario: Open start
- **WHEN** a 0.2 workspace holds a recurring intention with `window.calendar: ../2026-12`
- **THEN** migration is refused, naming it and a start date as the fix

#### Scenario: Acknowledgements survive
- **WHEN** a 0.2 workspace with a suppressed flag between two files is migrated
- **THEN** the acknowledgement has not lapsed

## MODIFIED Requirements

### Requirement: Objects are mutable live state

Objects SHALL be edited in place. A change of state (a window narrowing, a stability change, a status change) SHALL be an edit to the existing object, not the creation of a replacement. This is the opposite of DKF's append-only discipline and is deliberate: DKF records epistemic history, this specification records live prospective state, and a partial plan filled in incrementally remains the same plan.

The exceptions are: a retired object (see Retirement) SHALL NOT be edited further; and an instance of a recurring intention, when written, SHALL be a new object, not an edit of the recurring intention.

#### Scenario: Window narrowed
- **WHEN** an intention with window `2026-09` is resolved to a concrete placement
- **THEN** the same intention file is updated with the placement and its id is unchanged

### Requirement: Retirement is an appended record, never deletion

An object SHALL be retired by appending a single `retired` record to it, never by deleting its file and never by a status field. The one deletion this specification admits is of instances that say nothing beyond their rule, on request, during migration (see Migration from intentions/0.2). The record SHALL carry `kind` (per object type), optional `reason` (prose), `superseded_by` (required when and only when `kind` is `superseded`; an id, or on a terminus a list of two or more ids, see Retirement kinds in Intention), `adopted_as` (on a DESIRE, required when and only when `kind` is `adopted`, naming the INTENTION it became), `timestamp`, and `source`. Kinds are per type: intention `fulfilled`, `abandoned`, `superseded`, of which a terminus admits only `abandoned` and `superseded`; availability `retracted`, `superseded`; commitment `cancelled`; desire `abandoned`, `superseded`, `adopted`. An object with no `retired` record is active; no `status` field SHALL exist on any object. A retired object SHALL NOT be edited further, except that acknowledgement records MAY still be appended to it. `retired.kind` SHALL be part of the object's scheduling projection; `reason`, `superseded_by`, `adopted_as`, `timestamp`, and `source` SHALL NOT.

#### Scenario: Deletion attempted
- **WHEN** a tool is asked to remove an intention
- **THEN** it appends a `retired` record and refuses to delete the file

#### Scenario: Second retirement refused
- **WHEN** an object already carrying a `retired` record is retired again
- **THEN** the write is refused

#### Scenario: Retirement changes version
- **WHEN** a `retired` record is appended to an active intention
- **THEN** its version changes and it no longer participates in any flag as a live counterpart

#### Scenario: Adopted names an intention
- **WHEN** a DESIRE is retired with `kind: adopted` and `adopted_as` naming an availability
- **THEN** validation reports an error

#### Scenario: Terminus kinds
- **WHEN** a terminus is retired with `kind: fulfilled`
- **THEN** the write is refused

#### Scenario: List on a desire
- **WHEN** a DESIRE is retired with `kind: superseded` and `superseded_by` a list
- **THEN** validation reports an error

### Requirement: Validation

A `validate` operation SHALL check the whole workspace and report findings with severity `error`, `warning`, or `info`. Errors SHALL include: dangling references, unknown reference roles, cycles in the intention serves graph, unparseable EDTF or ISO 8601 values, unknown retirement kinds, `superseded` without `superseded_by`, duplicate active instances for one occurrence, an intention or availability with no author, `firm` on an intention whose `source` carries a harness and which has no `firmed_under`, `firmed_under` naming anything other than an active, firm policy of the intention's subject, `firmed_under` on a terminus, `auto_select` or `auto_firm` on an intention that is not a terminus, `cadence` on an object whose window has no calendar anchor, under `intentions/0.3` `cadence` on an unretired intention whose calendar anchor is open at the start, `habit` on an intention without `cadence`, `habit` in a workspace whose `format` is `intentions/0.1` (named with `migrate` as the fix), a sub-day RRULE part in `cadence`, a fractional duration on an all-day placement, a DESIRE carrying any field of an intention's temporal or deontic kind (`duration`, `window`, `stability`, `parties`, `cadence`, `auto_select`, `auto_firm`, `firmed_under`, `placement`, `acknowledgements`), a DESIRE `serves` entry with any role but `for-the-sake-of`, `adopted` without `adopted_as` or `adopted_as` naming anything but an intention, `superseded_by` on a desire naming anything but a desire, `fulfilled` on a terminus, `superseded_by` on a terminus naming or listing anything but a terminus of its subject, a list-valued `superseded_by` on any object but a terminus, a list-valued `superseded_by` with fewer than two entries or a repeated entry, `transparent` on a commitment born of a resolution, `external` on an intention with no `placement`, `external` on an intention with `parties`, two intentions carrying the same `external` `system` and `uid`, an imported commitment naming an intention whose `subject` is not one of its parties, an imported commitment naming an intention with `parties`, an imported commitment naming an intention that carries `external`, two unretired commitments naming one intention, an RFC 9557 suffix on a placement `start` that is not a bare IANA zone name (an offset-form suffix or any other suffix tag), the critical flag `!` on such a suffix, and a time-zone suffix on a calendar-day `start` or on any datetime other than a placement's `start`. Under `intentions/0.2` and later errors SHALL also include an intention that reaches no firm terminus of its own subject, named with the fix; under `intentions/0.1` that finding is a warning. Warnings SHALL include an unretired intention with an `in-order-to` or `instance-of` link to an intention retired as `abandoned`, naming the abandoned end; and a RESOLUTION record whose `selector` names a policy that is no longer firm or no longer active, as an act authorised when it happened under a policy since withdrawn; the placement it produced stands and is the person's to keep or re-resolve; and an intention, retired or not, whose `external` `system` and `uid` match an unretired commitment's `external`, naming both and the two fixes: if the commitment is the intention's own hold imported before it was recognised, retire the commitment as `cancelled`; if it is a real event that shares the UID, clear the intention's `external`; and an unretired imported commitment naming an intention whose placement differs from its own, naming both, with adopting again as the fix; a placement whose `start` carries an offset that differs from the offset its time-zone suffix gives at that instant in the reader's time-zone database, naming the object, both offsets, and a replacing selection as the fix that restores the local time it was placed at; and a placement whose time-zone suffix names a zone the reader's time-zone database does not know, naming the zone. Info SHALL include a tentative terminus, as a draft; under `intentions/0.3` an unretired instance of an unretired recurring intention whose `occurrence` the rule no longer yields, naming both, since the occasion may now be planned twice; an unretired intention with a `serves` entry whose supersession chain from its target passes through a terminus superseded by a list, naming the intention, that terminus and its successors, with re-pointing the entry to the successor or successors it is for as the fix; an unretired imported commitment whose only party is one particular and which names no intention and shares no `external` with an intention, as a commitment directed at no one that may be better recorded as an intention and adopted; and a workspace holding imported commitments whose `intentions.yaml` declares no `calendar.addresses`. Validation SHALL be runnable in continuous integration and SHALL exit non-zero on any error.

Where a write operation can determine that the result would fail validation with an error, it SHALL refuse the write. Where it can determine that the result would carry a warning, it SHALL accept the write and report the warning in its result. Write-time refusal is a convenience; validation is the invariant, because files may arrive by merge without passing through any write operation.

#### Scenario: Merge introduces error
- **WHEN** two branches each add one valid reference and the merged result contains a cycle
- **THEN** validation on the merged workspace reports the cycle as an error even though neither write was refused

#### Scenario: Unauthorised firming detected after the fact
- **WHEN** a merged intention carries `stability: firm`, a `source.harness`, and no `firmed_under`
- **THEN** validation reports an error naming the intention

#### Scenario: Workspace without termini under 0.1
- **WHEN** a workspace whose `format` is `intentions/0.1` holds intentions and no terminus
- **THEN** validation reports every non-terminus intention as unserved at warning level and exits zero

#### Scenario: Workspace without termini under 0.2
- **WHEN** a workspace whose `format` is `intentions/0.2` holds intentions and no terminus
- **THEN** validation reports every non-terminus intention as unserved at error level and exits non-zero

#### Scenario: Firmed under a draft
- **WHEN** an intention carries `firmed_under` naming a policy whose `stability` is `tentative`
- **THEN** validation reports an error naming the intention and the policy

#### Scenario: Selected under a policy since withdrawn
- **WHEN** a RESOLUTION record's `selector` names a policy that has since been set tentative or retired
- **THEN** validation reports a warning on the record and does not exit non-zero for it

#### Scenario: Habit on an instance
- **WHEN** a generated instance carries `habit: true`
- **THEN** validation reports an error naming the instance and the field

#### Scenario: Abandoned end
- **WHEN** an unretired intention serves `in-order-to` an intention retired as `abandoned`
- **THEN** validation reports a warning naming both and does not exit non-zero for it

#### Scenario: Habit in a 0.1 workspace
- **WHEN** a merged recurring intention in a workspace whose `format` is `intentions/0.1` carries `habit: true`
- **THEN** validation reports an error naming the intention, the field and `migrate`, and the intention's version is computed under the 0.1 projection, without `habit`

#### Scenario: Hold link on an intention with parties
- **WHEN** a merged intention with `parties` carries `external`
- **THEN** validation reports an error naming the intention and the commitment as the place for the link

#### Scenario: Hold imported before it was recognised
- **WHEN** an intention carries `external: {system: icalendar, uid: U}` and an unretired commitment with `origin: import` carries `external: {system: icalendar, uid: U}`
- **THEN** validation reports a warning naming the intention, the commitment and both fixes, and does not exit non-zero for it

#### Scenario: Cancelled duplicate is quiet
- **WHEN** the commitment sharing the intention's `external` is retired as `cancelled`
- **THEN** validation reports no warning for the pair

#### Scenario: Ticket directed at no one
- **WHEN** an unretired imported commitment's only party is the subject and it names no intention
- **THEN** validation reports it at info level, suggesting an intention that adopts it, and does not exit non-zero for it

#### Scenario: Two commitments for one intention
- **WHEN** a merged workspace holds two unretired commitments naming the same intention
- **THEN** validation reports an error naming both and the intention

#### Scenario: Offset-form zone suffix
- **WHEN** a merged placement carries `start: 2026-09-15T10:00:00+10:00[+10:00]`
- **THEN** validation reports an error naming the object and the field, and exits non-zero

#### Scenario: Critical flag
- **WHEN** a merged placement carries `start: 2026-09-15T10:00:00+10:00[!Australia/Melbourne]`
- **THEN** validation reports an error naming the object and the flag

#### Scenario: Offset and zone disagree
- **WHEN** a placement carries `start: 2026-09-15T10:00:00+11:00[Australia/Melbourne]`, and Melbourne's offset at that instant is `+10:00`
- **THEN** validation reports a warning naming the object, both offsets, and re-selection as the fix, and does not exit non-zero for it

#### Scenario: Zone unknown to the reader
- **WHEN** a placement's suffix names a zone that the reader's time-zone database does not contain
- **THEN** validation reports a warning naming the zone, the placement's instant is taken from its offset, and validation does not exit non-zero for it

#### Scenario: Dependent of a split
- **WHEN** A serves T `for-the-sake-of`, and T is superseded by `[U, V]`, both firm
- **THEN** validation reports A at info level, naming T, U and V and re-pointing as the fix, and does not exit non-zero for it

#### Scenario: Re-pointed dependent
- **WHEN** A, which served a split terminus T, is edited to serve U `for-the-sake-of` and no longer names T
- **THEN** validation reports nothing about A, and T's record still lists U and V

#### Scenario: One-to-one supersession is quiet
- **WHEN** A serves T `for-the-sake-of`, and T is superseded by the single firm terminus U
- **THEN** validation reports nothing about A

#### Scenario: Recurring intention with no start
- **WHEN** a merged recurring intention in a 0.3 workspace has `window.calendar: ../2026-12`
- **THEN** validation reports an error naming it and a start date as the fix

#### Scenario: The rule moved under a placed instance
- **WHEN** an instance with `occurrence: 2026-09-19`, a Saturday, is placed and its recurring intention's cadence is changed from `BYDAY=SA` to `BYDAY=SU`
- **THEN** validation reports the instance at info level, its placement stands, and validation does not exit non-zero for it

### Requirement: Workspace configuration

`intentions.yaml` SHALL declare `format`, `hash`, the resolver context default `resolver.timezone`, `resolver.horizon` (the planning horizon shared by resolution and the derivation or generation of occurrences; recommended `P4W`), `availability.default_horizon`, and `defaults.source.author`. It MAY declare `resolver.hemisphere` (`north` or `south`; absent means `north`), `resolver.step` (the candidate grid; absent means `PT15M`), `resolver.scope` (`personal`, `organisation`, or `public`; absent means `personal`), `defaults.subject`, and `calendar.addresses` (a map from a subject URI to a list of calendar addresses, such as `mailto:` URIs, that identify that particular in imported events; see Parties on import in Commitment); when `defaults.subject` is absent, every intention SHALL name its `subject` explicitly. `resolver.week_start` and `generation.horizon` SHALL NOT be declared. A reader finding an unknown key under `resolver` or `generation` SHALL ignore it and validation SHALL report it at info level.

#### Scenario: Minimal configuration
- **WHEN** a workspace is initialised for one person
- **THEN** `intentions.yaml` is written with `format`, `hash`, `resolver.timezone`, `resolver.horizon`, `availability.default_horizon`, `defaults.subject`, and `defaults.source.author` populated, and no `generation` section

#### Scenario: Default subject applied
- **WHEN** an intention is written without `subject` in a workspace whose `defaults.subject` is set
- **THEN** the file is written with `subject` equal to the workspace default

#### Scenario: Organisation workspace
- **WHEN** `defaults.subject` is absent and an intention is written without `subject`
- **THEN** the write is refused

#### Scenario: Southern hemisphere
- **WHEN** `intentions.yaml` declares `resolver.hemisphere: south`
- **THEN** a window of `2026-21` resolves to September through November 2026

#### Scenario: Stale keys
- **WHEN** an existing `intentions.yaml` still carries `resolver.week_start` or `generation.horizon`
- **THEN** they are ignored and validation reports them at info level

#### Scenario: Step and scope defaults
- **WHEN** `intentions.yaml` declares neither `resolver.step` nor `resolver.scope`
- **THEN** resolution uses a fifteen-minute grid and a `personal` scope ceiling

#### Scenario: Calendar addresses
- **WHEN** `intentions.yaml` declares `calendar.addresses` mapping `https://example.org/people/ben` to `[mailto:ben@example.org, mailto:ben@work.example]`
- **THEN** an imported attendee at either address becomes a party with `uri: https://example.org/people/ben`, and no hash of any object depends on the key

### Requirement: Format name and type names

The format SHALL be named the Intentions Format, with slug `intentions` and format version string `intentions/0.3` in the workspace marker. Object types SHALL be named DESIRE, INTENTION, AVAILABILITY, and COMMITMENT; record types RESOLUTION, ACKNOWLEDGEMENT, and RETIREMENT; embedded values WINDOW, DURATION, and PLACEMENT. No type name SHALL carry a `D` prefix or any other marker of a DKF relationship.

#### Scenario: Format version declared
- **WHEN** a workspace is initialised
- **THEN** `intentions.yaml` carries `format: intentions/0.3`

#### Scenario: Newer format refused
- **WHEN** a reader implementing `intentions/0.3` opens a workspace whose `format` is `intentions/0.4`
- **THEN** it refuses to read or write, naming both versions

#### Scenario: Older format accepted
- **WHEN** a reader implementing `intentions/0.3` opens a workspace whose `format` is `intentions/0.1` or `intentions/0.2`
- **THEN** it reads and writes it under that version's rules and shapes until the workspace is migrated
