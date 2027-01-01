# Object Model

## Purpose

Defines the storage, identity, reference, mutability, versioning, and validation rules shared by every object type in the intentions specification (WINDOW, DURATION, INTENTION, AVAILABILITY, RESOLUTION, COMMITMENT, ACKNOWLEDGEMENT), and the boundaries between this specification and the two systems it composes with: the Dialectical Knowledge Format (DKF) for the retrospective, contested, evidential layer, and iCalendar/JSCalendar for interpersonal calendar interchange.

The specification is standalone. It owns all prospective and temporal structure natively and composes with other systems by external reference only, never by shared object model.
## Requirements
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

### Requirement: Identifiers

Every object SHALL have an `id` composed of a type prefix, an underscore, and a UUIDv7. The prefix SHALL be `int` for intentions, `avl` for availability, `res` for resolutions, `cmt` for commitments, `des` for desires. WINDOW and DURATION are values embedded in their carrying object and SHALL NOT have ids of their own. Ids SHALL be immutable and SHALL remain resolvable for the life of the workspace, including after retirement.

#### Scenario: Reference to a retired object
- **WHEN** an object references an intention whose status is `abandoned`
- **THEN** the reference still resolves and validation does not report it as dangling

### Requirement: Outbound references only

An object SHALL store only its own outbound references, as a list of `{id, role}` entries. No object SHALL store inbound links. Any graph over objects (the intention serves graph, the window anchoring graph, commitment-to-intention links) SHALL be reconstructed by walking outbound references.

#### Scenario: Graph reconstruction
- **WHEN** a tool needs every intention that serves intention X
- **THEN** it derives them by scanning outbound `serves` references that target X, not by reading a stored inbound list on X

#### Scenario: Dangling reference
- **WHEN** an outbound reference targets an id that resolves to no file
- **THEN** validation reports an error naming the referencing object and the missing id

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

### Requirement: Versioning by projection hash

Every object SHALL have a version, defined as the hash of a canonical serialisation of that object's *scheduling projection*: the subset of its fields that bear on consistency checking, as enumerated in each object type's specification and frozen per format version. A projection SHALL be frozen from the moment any implementation writes the format version string into a file, not from any declaration; a change to any projection SHALL be a new format version, with one named exception. `habit` joined the INTENTION projection of `intentions/0.2` after files carried that string. It was admitted because it is optional and omitted at its documented default, so no existing hash moved. No other field SHALL be admitted this way: every further change to any projection, including another field omitted at its default, SHALL be a new format version. A reader older than an admitted field computes a different version for any object carrying it at a non-default value and does not apply its semantics, so a stored `counterpart_version` stays comparable only between readers that agree on the admitted fields. Prose fields (title, description, notes), `source`, `timestamp`, `version`, `firmed_under`, an intention's `external`, acknowledgement records, and the `reason`, `timestamp`, and `source` of a `retired` record SHALL be excluded from the projection. `retired.kind` SHALL be included.

A version identifies a state of one object, not the object: two objects whose projections are equal SHALL have equal versions, as every firm terminus of one subject that carries nothing else in its projection does, and a version SHALL be compared only together with the id of the object it was read from, as an acknowledgement's `counterpart_version` is with its `counterpart`.

The version SHALL be derived, never declared. The projection SHALL be expressed as a JSON object with values normalised first, serialised with the JSON Canonicalization Scheme (RFC 8785), and hashed with the algorithm named by `hash` in `intentions.yaml`. Normalisation SHALL be: EDTF expressions in shortest admitted form; ISO 8601 durations with zero components dropped, weeks folded into days (`P1W` becomes `P7D`), the time part re-expressed from its total seconds as hours, minutes and seconds (`PT90M` becomes `PT1H30M`, `PT60M` becomes `PT1H`), no conversion between the date part and the time part (`P1D` and `PT24H` stay distinct), and no conversion of months or years, with a zero duration written `P0D`; datetimes as RFC 3339 UTC with seconds, any RFC 9557 time-zone suffix dropped; every set-valued list sorted, namely references by id then role, commitment `parties` by `uri`, and string lists (`location`, `activities`, intention `parties`, `displaced`) lexically; absent optional fields omitted; and a boolean equal to its documented default omitted, so that an explicit `transparent: false` hashes as absent. The version SHALL be written as `<algorithm>:<lowercase hex>`. This version of the format admits only `sha256`.

Every object and every RESOLUTION record SHALL carry its computed version in the file under `version`, immediately after `id` in canonical order. The computed value is authoritative; validation SHALL report a warning when the written value disagrees, and tools SHALL use the computed value.

#### Scenario: Prose edit does not change version
- **WHEN** only an intention's description is edited
- **THEN** its version is unchanged

#### Scenario: Window edit changes version
- **WHEN** an intention's window is edited
- **THEN** its version changes and the `version` line in the file changes with it

#### Scenario: Stale cached version
- **WHEN** a file carries a `version` that differs from the computed value
- **THEN** validation reports a warning and tools use the computed value

#### Scenario: Source edit does not change version
- **WHEN** only an object's `source.model` is edited
- **THEN** its version is unchanged

#### Scenario: Normalisation before hashing
- **WHEN** two files carry `duration: PT1H` and `duration: PT60M`
- **THEN** their projections hash identically

#### Scenario: Date and time parts stay distinct
- **WHEN** two files carry `duration: P1D` and `duration: PT24H`
- **THEN** their projections hash differently

#### Scenario: Set order does not matter
- **WHEN** two files carry `location: [home, office]` and `location: [office, home]`
- **THEN** their projections hash identically

#### Scenario: Explicit default boolean
- **WHEN** one commitment file carries `transparent: false` and another omits `transparent`, all else equal
- **THEN** their projections hash identically

#### Scenario: Version missing
- **WHEN** an object file carries no `version`
- **THEN** validation reports a warning and a writer touching the file adds it

#### Scenario: Admitted field at its default
- **WHEN** a 0.2 reader that knows `habit` and one that predates it each hash a recurring intention that omits `habit`
- **THEN** they compute the same version

#### Scenario: Admitted field set
- **WHEN** a 0.2 reader that knows `habit` and one that predates it each hash a recurring intention carrying `habit: true`
- **THEN** they compute different versions, and the older reader reports the written version as stale

#### Scenario: No further admission
- **WHEN** a later revision of this text adds another optional field, omitted at its default, to a projection
- **THEN** that revision names a new format version

#### Scenario: Hold link is outside the projection
- **WHEN** a harness sets or replaces `external` on an intention
- **THEN** the intention's version is unchanged, its acknowledgements do not lapse, and no format version is involved

#### Scenario: Zone suffix outside the projection
- **WHEN** a placement's `start` gains, changes, or loses an RFC 9557 time-zone suffix and nothing else changes
- **THEN** the object's version is unchanged and no acknowledgement naming it lapses

#### Scenario: Two termini share a version
- **WHEN** two firm, unretired termini of one subject differ only in `title`
- **THEN** they carry the same version, validation reports nothing, and an acknowledgement or citation naming one by id and version does not match the other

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

### Requirement: Composition with DKF by reference only

This specification SHALL NOT depend on any DKF object, schema, or tool to exist or validate. Any record outside this format, a DKF claim among them, MAY cite an object here by id, optionally with its version; nothing here changes when it does. Objects in this specification MAY carry an informal `reference` (a URI or other string) pointing at any record outside this format, with no resolvability contract. This specification SHALL state no requirement on how DKF or any other format is written or used.

#### Scenario: Terminus points at a claim the person holds
- **WHEN** an intention's terminus carries `reference: clm_...`
- **THEN** validation does not attempt to resolve it and does not report it if the target is absent

#### Scenario: A reference that is a URI
- **WHEN** a desire carries `reference: https://example.com/notes/why-i-run`
- **THEN** validation does not attempt to resolve it and does not report it

### Requirement: Composition with iCalendar and JSCalendar by reference only

This specification SHALL NOT embed iCalendar or JSCalendar grammar beyond three deliberate reuses: ISO 8601 durations, RRULE-shaped cadence expressions, and the RFC 9253 temporal relation vocabulary. A COMMITMENT MAY carry an external calendar UID, and a placed INTENTION with no `parties` MAY carry the UID of the hold written for its placement; no other object type SHALL reference an external calendar object. Recurrence exception handling, timezone definitions, alarms, attendee delegation, and iTIP negotiation SHALL remain entirely in the external system. A placement's RFC 9557 time-zone suffix names a zone in the IANA time zone database and carries none of its rules; it is a reference, as a location URI is, and not a timezone definition.

#### Scenario: Imported event
- **WHEN** an iCalendar event is imported
- **THEN** exactly one COMMITMENT is created carrying the event's UID, and no WINDOW, INTENTION, or AVAILABILITY is created from it, unless the UID is an intention's hold, in which case nothing is created

#### Scenario: Zone name, not definition
- **WHEN** an iCalendar event with `DTSTART;TZID=Australia/Melbourne` and a `VTIMEZONE` for that zone is imported
- **THEN** the commitment's `placement.start` carries `[Australia/Melbourne]` and nothing of the `VTIMEZONE` is stored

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

### Requirement: Migration from intentions/0.1

A workspace SHALL move from `intentions/0.1` to `intentions/0.2` only by an explicit `migrate` operation, the person's act. A 0.2 reader SHALL apply the 0.1 rules to a 0.1 workspace only where 0.2 changed a projection or a refusal; every other rule of this specification SHALL apply to a 0.1 workspace the moment a 0.2 implementation writes it. Migration SHALL: rewrite each commitment's `origin` from the 0.1 union shape to `origin: resolution` with a sibling `resolution`, or `origin: import`; rename `duration` to `capacity` and `conditional` to `activities` on every availability; recompute every version under 0.2; rewrite `counterpart_version` on every acknowledgement whose counterpart's version changed only because of the migration, so that no acknowledgement lapses for a change in shape; regenerate the index; and rewrite `format` in `intentions.yaml`. Nothing else SHALL change: no id, no field a person wrote, no `source`, no `timestamp`, no `retired` record. Migration SHALL refuse to rewrite `format` while any intention is unserved under the 0.2 rule, naming them, so that the walk-up to termini happens before the refusal applies.

#### Scenario: Acknowledgement carried across
- **WHEN** an intention carries an acknowledgement whose counterpart is a resolution-born commitment and the workspace is migrated
- **THEN** the acknowledgement's `counterpart_version` is the commitment's new version and the acknowledgement has not lapsed

#### Scenario: Migration refused while unserved
- **WHEN** a 0.1 workspace holding an unserved intention is migrated
- **THEN** `format` is not rewritten and the refusal names the intention

#### Scenario: Additive rule applies before migration
- **WHEN** a 0.2 implementation edits an intention in a 0.1 workspace
- **THEN** the intention's `timestamp` is the time of that write, and a desire in the same workspace may carry `parties`

#### Scenario: Nothing else moves
- **WHEN** a 0.1 workspace with no commitments, no availability and no acknowledgements is migrated
- **THEN** only `format`, the index, and the recomputed `version` lines change

### Requirement: Source attribution

Every object and record SHALL carry a `source` block with fields `author` (a URI or name identifying the person on whose behalf the object was written), `harness` (the agent harness that wrote it, if any), and `model` (the model identifier, if any). `author` SHALL be required on INTENTION and AVAILABILITY. `harness` alone SHALL be sufficient on RESOLUTION, ACKNOWLEDGEMENT, and retirement records only when `author` is also present on the object they concern. A writer SHALL apply the workspace default `source.author` from `intentions.yaml` when the caller omits it. `source` SHALL be excluded from every scheduling projection.

#### Scenario: Harness drafts an intention
- **WHEN** a harness writes an intention on a person's behalf with the workspace default author
- **THEN** the file carries `source.author` set to that person and `source.harness` set to the harness, and both are visible in the diff

#### Scenario: Intention without author
- **WHEN** an intention is written with `source.harness` but no `source.author` and no workspace default
- **THEN** the write is refused and validation reports an error

#### Scenario: Attribution correction does not lapse acknowledgements
- **WHEN** an object's `source.author` is corrected after a counterpart acknowledged a flag against it
- **THEN** its version is unchanged and the acknowledgement remains in force

The person's own act is recorded by two conventions, one per kind of file. On a live object, the absence of an authorising policy means the person acted: `firmed_under` is absent when the person firmed. On a record, the actor SHALL always be written, `selector: person` when the person selected, because a record is read on its own and absence there would be silence.

#### Scenario: Person's act on an object and on a record
- **WHEN** a person firms an intention and then selects a candidate for it
- **THEN** the intention carries no `firmed_under` and the resolution record carries `selector: person`

### Requirement: Timestamps

Every object and record SHALL carry a `timestamp`: the assertion time as an RFC 3339 UTC datetime with seconds. On a record it is the time of the act. On an object it is the time of the object's last write: each edit is a new assertion, and the history is git's. Creation time is carried by the id. The timestamp MAY precede the minting instant embedded in the id, and consumers MUST NOT require the two to agree. `timestamp` SHALL be excluded from every scheduling projection.

#### Scenario: Backdated availability
- **WHEN** an availability learned from a conversation last week is recorded today with last week's `timestamp`
- **THEN** the file is valid and its default validity horizon is measured from last week

#### Scenario: Timestamp correction does not change version
- **WHEN** only an object's `timestamp` is corrected
- **THEN** its version is unchanged

#### Scenario: Edit updates the timestamp
- **WHEN** an intention's window is edited
- **THEN** its `timestamp` is the time of that edit and its version changes for the window, not for the timestamp

### Requirement: Canonical field order

Each object type's specification lists its fields in canonical order, with `version` immediately after `id`. Writers SHALL emit fields in that order; readers MUST accept any order and MUST NOT reject a file for its field arrangement. Fields an implementation adds beyond this specification SHALL be written after all specified fields. Writers SHALL use one style per kind of value: lists of strings (`location`, `activities`, intention `parties`, `displaced`) as block sequences, sorted as in the projection; small records (`serves` entries, ranged durations, `gap`, policy conditions) as flow mappings; multi-line prose as a literal block scalar; everything else in block style. A boolean equal to its documented default SHALL be omitted.

#### Scenario: Reordered file accepted
- **WHEN** a file lists `window` before `title`
- **THEN** it is read correctly and validation does not report it

#### Scenario: Two writers agree
- **WHEN** two implementations write the same intention
- **THEN** the files are byte-identical

#### Scenario: List style
- **WHEN** a writer emits an availability with two `activities` terms and one serves entry
- **THEN** `activities` is a block sequence of two lines and the serves entry is a one-line flow mapping

### Requirement: Derived index

`index.yaml` SHALL be a derived cache of the object files, regenerated by an `index` operation and verified by `index --check`. Each entry SHALL carry the object's `id`, type, `subject`, file path, projection version, `retired.kind` if any, and the ids of its outbound references, and nothing not derivable from the file. Readers MUST treat any disagreement between the index and a file as an index defect and use the file; validation SHALL report such drift as a warning. The index SHALL be committed alongside the objects and a merge conflict in it SHALL be resolved by regeneration.

#### Scenario: Index drift
- **WHEN** an object file's window is edited without re-running `index`
- **THEN** validation reports a warning naming the entry and tools use the file's value

#### Scenario: Merge conflict
- **WHEN** two branches both regenerate `index.yaml`
- **THEN** the merged index is produced by running `index` again, not by hand-merging

### Requirement: Workspace conventions file

A workspace MAY carry `intentions.md`, a prose conventions file for agents and people, recording among other things the activity-type terms in use. It SHALL have no schema and SHALL NOT be read by validation.

#### Scenario: Conventions present
- **WHEN** `intentions.md` lists the term `deep-work`
- **THEN** validation behaviour is unchanged and an agent reads the file for guidance

### Requirement: Multiple subjects per workspace

A workspace MAY hold objects for several subjects, and validation SHALL NOT require that every object share one subject. Reading another workspace's objects (federation) is deferred from this version: scope visibility is defined within one workspace, and a resolver has no supply for a party whose availability is held elsewhere. A party the workspace holds no availability for at all is untracked rather than unavailable, and resolution treats them as unconstrained (see Resolution); a workspace SHALL NOT write an availability for a party in order to make a resolution succeed, because an availability is an assertion about that particular's capacity and inventing one records a fact nobody asserted.

#### Scenario: Room in a personal workspace
- **WHEN** a personal workspace holds an availability whose `subject` is a room URI
- **THEN** it is valid and resolution uses it for intentions listing that room in `parties`

#### Scenario: Party held elsewhere
- **WHEN** an intention lists a party for which no availability exists in this workspace
- **THEN** that party is untracked, contributes no supply constraint, and resolution places against the tracked parties' supply

#### Scenario: No manufactured supply
- **WHEN** a harness cannot place an intention naming an external party
- **THEN** it reports what stands in the way and does not write an availability whose subject is that party

### Requirement: Workspace discovery

Tools SHALL locate the workspace by, in order of precedence: a `--workspace` argument; the `INTENTIONS_WORKSPACE` environment variable; the nearest ancestor directory containing `intentions.yaml` or a `.intentions` pointer file whose content is the workspace path. An environment variable naming a directory with no `intentions.yaml` SHALL be an error, not a fallback to the search.

#### Scenario: Pointer file
- **WHEN** a tool runs in a directory whose ancestor holds `.intentions` containing `/home/ada/planning`
- **THEN** the workspace at `/home/ada/planning` is used

#### Scenario: Bad environment variable
- **WHEN** `INTENTIONS_WORKSPACE` names a directory with no `intentions.yaml`
- **THEN** the tool exits with the no-workspace code rather than searching ancestors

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

### Requirement: A misplaced file is reported and still read

Under `intentions/0.3`, an object file anywhere under a type directory other than at the path its id derives SHALL be a validation error naming the file, its derived path and `migrate` as the fix. Readers SHALL still read it, so that a plan is not hidden from resolution or consistency. Where one id has files at two paths, validation SHALL report an error naming both, and readers SHALL use the one at the derived path, or refuse to read the workspace where neither is. An object whose id is not a UUIDv7 SHALL be a validation error.

#### Scenario: File at the old path
- **WHEN** a merge leaves a placed intention at `intentions/<id>.yaml` in a 0.3 workspace
- **THEN** validation exits non-zero naming it and `migrate`, and resolution still treats its placement as occupying time

#### Scenario: Two copies
- **WHEN** a merge leaves one id at both `intentions/<id>.yaml` and its month path
- **THEN** validation reports an error naming both, and tools use the one at the month path

