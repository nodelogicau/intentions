## ADDED Requirements

### Requirement: Occurrences are derived

Under `intentions/0.3`, the occurrences of an unretired recurring intention that does not carry `habit` SHALL be computed from its `cadence` and `window` whenever they are read, and SHALL NOT be written to disk by any read. A derived occurrence SHALL have no `id` and no file. It SHALL be identified by its recurring intention's id and its `occurrence`, the EDTF granule the cadence produced. Its fields and scheduling projection SHALL be those a materialised instance would have if written unchanged, with `stability: tentative`.

An occurrence SHALL NOT be derived where any instance of that recurring intention carries the same `occurrence`, whether or not that instance is retired. Absent a range from the caller, the occurrences in view SHALL be those whose computed window ends after `now` and starts before `now` plus `resolver.horizon`. A retired recurring intention SHALL derive none.

A derived occurrence is grounded through its recurring intention, and SHALL NOT be reported separately as unserved.

#### Scenario: Reading writes nothing
- **WHEN** a weekly Tuesday recurring intention exists and occurrences, `unresolved`, `check` and `resolve` are each run over a horizon containing four Tuesdays
- **THEN** four occurrences are considered and no file is created or changed

#### Scenario: An edit reaches untouched occurrences
- **WHEN** the recurring intention's `duration` is edited from `PT1H` to `PT45M`
- **THEN** every derived occurrence has `duration: PT45M`, and instances already materialised keep `PT1H`

#### Scenario: A skipped occasion stays skipped
- **WHEN** an instance with `occurrence: 2026-09-15` is retired as `abandoned`
- **THEN** no occurrence is derived for 2026-09-15, and 2026-09-22 is derived as before

#### Scenario: A moved occasion is not derived twice
- **WHEN** the occurrence 2026-09-19 is edited to `window.calendar: 2026-09-20`
- **THEN** the instance carries `occurrence: 2026-09-19` and no occurrence is derived for 2026-09-19

#### Scenario: A window past midnight is still in view
- **WHEN** a daily recurring intention has `clock: 23:00/00:30` and `now` is 00:10 on 2026-10-10 local time
- **THEN** the occurrence 2026-10-09 is in view

#### Scenario: Ending the arrangement
- **WHEN** a recurring intention with no instances is retired as `abandoned`
- **THEN** it derives no occurrences and no other object needs retiring

### Requirement: An occurrence is materialised by the first act on it

A write that acts on a derived occurrence SHALL write it as an instance in the same act. The acts are: selecting a placement for it, adopting a commitment for it, retiring it, editing it, firming it, acknowledging a flag on it or naming it as counterpart, and writing a reference to it from another object, including a relational anchor's target. The instance SHALL be a new INTENTION with a newly minted `id`, the fields stated in Recurring intentions and generated instances, and the `source` and `timestamp` of that act. Every rule that governs the act on an existing intention SHALL govern it here. If the act is refused, nothing SHALL be written.

An occurrence MAY be acted on whenever the rule yields it, including when it is past or beyond the horizon, subject to the act's own rules. An act naming an occurrence the rule does not yield, or one of a retired recurring intention or a habit, SHALL be refused with the reason. An act naming an occurrence that already has an instance SHALL apply to that instance, the unretired one where there is one.

No operation SHALL materialise an occurrence without such an act.

#### Scenario: Placing
- **WHEN** a person selects a candidate for the occurrence 2026-09-15
- **THEN** an instance with `occurrence: 2026-09-15` and the placement is written, and the RESOLUTION record's `intention` is its id

#### Scenario: Marking a past occasion done
- **WHEN** on 2026-09-17 the person retires the occurrence 2026-09-15 as `fulfilled`
- **THEN** an instance is written carrying that `retired` record

#### Scenario: Refused act leaves nothing
- **WHEN** a harness firms a derived occurrence without naming a policy
- **THEN** the write is refused and no instance exists

#### Scenario: Referring to an occurrence
- **WHEN** an intention is written whose relational anchor targets the occurrence 2026-09-15
- **THEN** the instance is written and the anchor's `target` is its id

#### Scenario: Not an occurrence
- **WHEN** an act names 2026-09-16 for a recurring intention that yields only Tuesdays
- **THEN** it is refused, naming the rule

### Requirement: An untouched occurrence lapses without record

When the window of a derived occurrence has passed, it SHALL leave the default view and nothing SHALL be written. The format makes no claim about whether it was done. A listing over a past range SHALL be computed from the recurring intention as it now stands and SHALL NOT be presented as a record of what was planned at the time.

#### Scenario: The day passes
- **WHEN** the window of an untouched occurrence ends
- **THEN** `unresolved` no longer lists it, and the workspace is unchanged

## MODIFIED Requirements

### Requirement: Intention fields

An INTENTION SHALL carry, in canonical order: `id`; `version`; `subject` (a URI identifying the particular, as Core Object Types defines it, whose intention this is; required on disk, applied from the workspace default when omitted by the caller); `title` (prose); optional `description` (prose); optional `duration`; optional `window`; `stability` (one of `tentative`, `firm`); optional `firmed_under` (the id of the policy under which a harness set `firm`); optional `activity`; optional `location` (a list of absolute URIs at one of which the intention must happen; absent means anywhere); optional `parties` (bare URIs of other required particulars, whose availability resolution must satisfy; a different shape from a commitment's `parties`, which carry a status); `serves` (a list of outbound references, possibly empty); optional `cadence`; optional `habit` (boolean, default false; recurring intentions only, see Habit); optional `occurrence` (on generated instances only); optional `placement`; optional `external` (`{system: icalendar|jscalendar, uid}`, the link to the calendar hold written for the placement; see Calendar hold); optional `preference` (see Resolution); optional `auto_select` and `auto_firm` (termini only); optional `reference` (an informal pointer to any record outside this format, as a URI or other string; never resolved); `source`; `timestamp`; `acknowledgements` (see Consistency); and at most one `retired` record.

The scheduling projection of an INTENTION SHALL be: `subject`, `duration`, `window`, `stability`, `activity`, `location`, `parties`, `serves`, `cadence`, `habit`, `occurrence`, `placement`, `retired.kind`. `version`, `firmed_under` and `external` are not in it. `habit` is in the projection from `intentions/0.2` on; 0.2 admitted it after files carried that string (see Versioning by projection hash in Object model). The `intentions/0.1` projection is the same list without `habit`.

#### Scenario: Minimal intention
- **WHEN** an intention is written with only `title` and `stability: tentative` in a workspace with default `subject` and `source.author`
- **THEN** it is valid, the file carries `version` after `id`, the default `subject`, `source.author`, and a `timestamp`, it carries no window or duration, and it cannot be resolved until it has both

#### Scenario: Subject without default
- **WHEN** an intention is written without `subject` in a workspace with no `defaults.subject`
- **THEN** the write is refused

#### Scenario: Own supply is by subject
- **WHEN** an intention with `subject: https://example.org/people/ben` is resolved
- **THEN** its own supply is the eligible availability whose `subject` is that URI

#### Scenario: Habit changes the version
- **WHEN** the person sets `habit: true` on a recurring intention
- **THEN** the file carries `habit` immediately after `cadence` and the intention's version changes

#### Scenario: Hold link does not change the version
- **WHEN** a harness sets `external` on a placed intention with no `parties`
- **THEN** the file carries `external` immediately after `placement` and the intention's version is unchanged

### Requirement: Recurring intentions and generated instances

An INTENTION carrying `cadence` is a recurring intention, and its window SHALL carry a calendar anchor for the cadence to expand within. Instances SHALL be new INTENTION objects, each carrying `serves: [{id: <recurring>, role: instance-of}]`, `occurrence` (the EDTF granule the cadence produced), a `window` whose `calendar` is that occurrence and whose `clock` is the recurring intention's `clock` when it has one, and the recurring intention's `subject`, `title`, `description`, `duration`, `activity`, `location`, and `parties` as they stand when the instance is written, unless overridden. Under `intentions/0.3` an instance is written only when an act requires it (see An occurrence is materialised by the first act on it). Each instance has its own stability, resolution lifecycle, and retirement. Recurrence SHALL NOT be an attribute of WINDOW. A recurring intention is not a terminus and SHALL NOT carry `auto_select` or `auto_firm`.

#### Scenario: Instance generation
- **WHEN** a recurring intention has `cadence: FREQ=WEEKLY;BYDAY=TU` and its occurrence in week 2026-W37 is materialised
- **THEN** a new intention is created with `occurrence: 2026-09-15`, `window.calendar: 2026-09-15`, the recurring intention's `subject`, and `serves: [{id: <recurring>, role: instance-of}]`

#### Scenario: Instance keeps place and hours
- **WHEN** a recurring intention has `window: {calendar: 2026-09/2026-12, clock: 09:00/12:00}` and `location: [home]`
- **THEN** each instance carries `window: {calendar: <occurrence>, clock: 09:00/12:00}` and `location: [home]`

#### Scenario: Skip one occurrence
- **WHEN** an occurrence is retired with `kind: abandoned`
- **THEN** the recurring intention is unchanged and later occurrences are unaffected

#### Scenario: End the arrangement
- **WHEN** a recurring intention is retired
- **THEN** no further occurrences are derived or generated, and existing active instances are unaffected until retired individually

#### Scenario: Recurring intention with a condition
- **WHEN** an intention with `cadence` is written with `auto_firm`
- **THEN** the write is refused and validation reports an error

### Requirement: Instance generation

This requirement applies only to a workspace whose `format` is `intentions/0.1` or `intentions/0.2`. Under `intentions/0.3`, `generate` SHALL be refused, naming derivation, and resolution SHALL create no instance. In an older workspace, instances of a recurring intention SHALL be materialised by a `generate` operation over a horizon window, which resolution SHALL also run over its own horizon. Generated instances SHALL be written to disk immediately as INTENTION objects. Each instance SHALL carry `occurrence`, the EDTF granule the cadence produced, and generation SHALL be idempotent over that key: generating again over an overlapping horizon SHALL create no second active instance for the same recurring intention and occurrence, and validation SHALL report such a duplicate as an error. `generate` SHALL create no instance for a recurring intention carrying `habit`. The horizon is `resolver.horizon` in `intentions.yaml`, the one planning horizon shared with resolution; the recommended default is four weeks (`P4W`). No background generation SHALL occur.

#### Scenario: Idempotent generation
- **WHEN** in a 0.2 workspace `generate` runs twice over horizons that both include 2026-09-15 for a weekly Tuesday recurring intention
- **THEN** exactly one active instance with `occurrence: 2026-09-15` exists

#### Scenario: Skipped then regenerated
- **WHEN** the instance for 2026-09-15 is retired as `abandoned` and `generate` runs again over that week
- **THEN** no new instance for 2026-09-15 is created

#### Scenario: Resolution generates
- **WHEN** in a 0.2 workspace resolution runs for an intention whose window lies in the next two weeks
- **THEN** instances of every recurring intention with occurrences within `resolver.horizon` exist on disk before candidates are ranked

#### Scenario: A habit generates nothing
- **WHEN** `generate` runs over a horizon containing occurrences of a recurring intention carrying `habit`
- **THEN** no instance is created for it

#### Scenario: Generate under 0.3
- **WHEN** `generate` is run in a workspace whose `format` is `intentions/0.3`
- **THEN** it is refused, naming the listing of occurrences, and no file is written

### Requirement: Habit

A recurring intention MAY carry `habit: true`, meaning the person holds it as habit: its context cues it and it needs no plan. `habit` SHALL be admitted only on an intention carrying `cadence`. A write that sets `habit` to true SHALL be refused when its `source` carries a harness, and no policy SHALL authorise it. A write that clears `habit` MAY carry a harness. Because `source` records the last write, whether the person set `habit` is checked at write time only.

`habit` SHALL be admitted under `intentions/0.2` and later, and not under `intentions/0.1`. In a workspace whose `format` is `intentions/0.1`, a write that sets `habit` SHALL be refused, naming `migrate`. A reader of 0.2 or later SHALL give a `habit` found in a 0.1 workspace no effect on generation, resolution, `unresolved` or consistency, and SHALL hash the object without it.

Habit SHALL change nothing about the intention's own standing. It stays unretired, keeps its `stability`, and remains subject to the grounding rule. Its `serves` chain is walked like any other.

An instance is *dormant* when it is unplaced and unretired and its `instance-of` target carries `habit`. Habituation SHALL write nothing to existing instances. A dormant instance is refused by resolution (see Resolution), omitted by `unresolved` (see Harness tools), and not counted by `intention-inconsistency` (see Consistency). A placed instance of a habit is not dormant. A habit SHALL derive no occurrences. Clearing `habit` ends dormancy, and occurrences are derived again, or, in a 0.2 workspace, `generate` resumes over the horizon.

#### Scenario: The person habituates
- **WHEN** a write whose `source` carries no harness sets `habit: true` on a recurring intention
- **THEN** the write is accepted, no instance is created, retired or edited, and the recurring intention stays active

#### Scenario: A harness habituates
- **WHEN** a write whose `source.harness` is set sets `habit: true` on a recurring intention
- **THEN** the write is refused, naming the act as the person's

#### Scenario: Habit on a one-off
- **WHEN** an intention without `cadence` carries `habit: true`
- **THEN** validation reports an error naming the field

#### Scenario: Dormant instances
- **WHEN** a recurring intention with three unplaced instances and one placed instance in the horizon is habituated
- **THEN** the three unplaced instances are dormant and the placed instance keeps its placement and is checked as before

#### Scenario: Revert
- **WHEN** a harness clears `habit` on a recurring intention whose unplaced instances were dormant
- **THEN** the write is accepted, those instances are no longer dormant, and every other occurrence in the horizon is in view again

#### Scenario: A habit outlives its reason
- **WHEN** the firm terminus a habit serves `for-the-sake-of` is set tentative by the person
- **THEN** validation reports the habit as unserved at the format's level for unserved intentions, naming it and the fix

#### Scenario: Habit in a 0.1 workspace
- **WHEN** the person sets `habit: true` on a recurring intention in a workspace whose `format` is `intentions/0.1`
- **THEN** the write is refused, naming `migrate`

#### Scenario: Merged habit under 0.1
- **WHEN** `generate` runs in a workspace whose `format` is `intentions/0.1` and a recurring intention there carries `habit: true` by merge
- **THEN** instances are generated as if `habit` were absent

#### Scenario: A habit derives nothing
- **WHEN** occurrences are listed in a 0.3 workspace for a recurring intention carrying `habit`
- **THEN** none are returned, and the reason is given when the listing named it
