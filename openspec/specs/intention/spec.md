# Intention

## Purpose

Defines INTENTION, the third leg of the duration/window/intention triad and the object that carries what a person means to do. The design draws on Heidegger's account of projection (Entwurf) and the referential totality of in-order-to relations terminating in a for-the-sake-of-which, and on Bratman's planning theory: intentions are future-directed, conduct-controlling, resistant to casual reconsideration, mutually consistent, filled in incrementally, and terminate in self-governing policies.

An intention involves no other party. When it must interlock with someone else it crystallises into a COMMITMENT.
## Requirements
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

### Requirement: Stability

`stability` SHALL be `tentative` or `firm`. A firm intention SHALL be treated by resolution as costly to reconsider; a tentative one as cheap. Changing stability SHALL be an explicit edit and SHALL change the version. `firm` SHALL be set only by an act whose `source` carries no `harness`, or by a harness acting under a policy of the subject whose `auto_firm` condition the intention satisfies, in which case the write SHALL set `firmed_under` to that policy's id. `firmed_under` SHALL be required on any intention whose `stability` is `firm` and whose `source` carries a harness, and SHALL name an active, firm terminus of the same subject carrying `auto_firm`. A person firming by their own act SHALL leave `firmed_under` absent. Whether the condition was satisfied is checked at write time; validation checks that the named policy exists, is a policy, and is firm. A person withdrawing a policy, by setting it tentative or retiring it, withdraws what rested on it: every intention firmed under it is then in error until the person re-firms it by their own act or sets it tentative.

#### Scenario: Firming
- **WHEN** a person marks an intention `firm`
- **THEN** subsequent resolutions of other intentions rank placements that would displace it below placements that would not, and the file carries no `firmed_under`

#### Scenario: Harness firms without policy
- **WHEN** a write whose `source.harness` is set changes `stability` to `firm` and names no policy
- **THEN** the write is refused and validation reports an error

#### Scenario: Harness firms under policy
- **WHEN** a harness firms a twenty-minute intention citing a terminus of the subject carrying `auto_firm: {max_duration: PT30M}`
- **THEN** the write is accepted, the file carries `firmed_under: <policy id>`, and the version changes only for the stability edit

#### Scenario: Policy named is not a policy
- **WHEN** an intention carries `firmed_under` naming an intention with a window or without `auto_firm`
- **THEN** validation reports an error

#### Scenario: Harness drafts tentative
- **WHEN** a harness writes a new intention with `stability: tentative`
- **THEN** the write is accepted

#### Scenario: Policy named is a draft
- **WHEN** an intention carries `firmed_under` naming a policy whose `stability` is `tentative`
- **THEN** validation reports an error naming the intention and the policy to firm

#### Scenario: Policy withdrawn after firming
- **WHEN** a person sets a policy tentative after a harness has firmed an intention under it
- **THEN** validation reports that intention in error, and the finding says to re-firm by the person's own act or set it tentative

### Requirement: The serves graph has two teleological roles

Each entry in `serves` SHALL be `{id, role}` where `role` is one of `in-order-to` (this intention is a means to the target intention), `for-the-sake-of` (the target is this intention's terminus), or `instance-of` (this intention is a generated instance of the target recurring intention). No other role SHALL be admitted on `serves`. RFC 9253 relation types SHALL NOT be used on `serves`; temporal relations belong to WINDOW.

The serves graph is a directed acyclic graph, not a tree: an intention MAY serve several targets and several intentions MAY converge on one target.

#### Scenario: Multiple ends
- **WHEN** an intention lists two `in-order-to` targets
- **THEN** both are valid and the intention appears under both when the graph is walked inward

#### Scenario: Unknown role
- **WHEN** `serves` contains `{id: int_B, role: PARENT}`
- **THEN** the write is refused and validation reports an error

### Requirement: Terminus

A terminus is an INTENTION with no `serves` entries, no `window`, and no `duration`: a practice the person holds ("following through") or a policy. A terminus MAY carry `reference` pointing informally at a record of what the person holds about the practice, such as a claim in a knowledge store; it is never resolved. A terminus SHALL NOT carry outbound `serves` references; validation SHALL report an error if an intention targeted by a `for-the-sake-of` reference has any `serves` entries. The word "standing intention", where used, means a terminus, never a recurring intention.

A terminus that is a practice SHOULD be titled as something the person chooses to keep doing, not as who they are and not as something that can be finished: "following through", not "being someone who follows through" and not "follow through on the board pack". The test is whether the title could ever be done. A terminus has no window and no duration and is never finished, so a title that could be finished names a task, and a title that names a property of the person names an identity rather than a choice. Validation SHALL NOT reject a terminus for its wording.

A terminus is the person's word. A terminus is inert until it is `firm`: it grounds nothing and authorises nothing. No policy applies to a terminus, so `firm` on a terminus SHALL come only from an act whose `source` carries no harness. A harness MAY write a terminus with `stability: tentative`; validation SHALL report a tentative terminus at info level as a draft, and it grounds no intention until the person firms it. A terminus grounds only intentions of its own `subject`.

#### Scenario: Chain closes on a terminus
- **WHEN** intention A serves B `in-order-to` and B serves T `for-the-sake-of`, and T has no `serves`
- **THEN** validation passes and T is reported as the terminus of A

#### Scenario: Terminus with outbound reference
- **WHEN** an intention targeted by `for-the-sake-of` itself carries a `serves` entry
- **THEN** validation reports an error on the terminus

#### Scenario: Terminus titled as a task
- **WHEN** a terminus is titled "follow through on the board pack" rather than "following through"
- **THEN** validation passes, and a conforming conventions file or skill MAY advise the practice form

#### Scenario: Terminus titled as an identity
- **WHEN** a terminus is titled "being someone who follows through" rather than "following through"
- **THEN** validation passes, and a conforming conventions file or skill MAY advise the practice form

#### Scenario: Harness drafts a terminus
- **WHEN** a write whose `source.harness` is set creates a terminus with `stability: tentative`
- **THEN** the write is accepted, validation reports the terminus as a draft at info level, and intentions reaching only it are unserved

#### Scenario: Harness firms a terminus under a policy
- **WHEN** a write whose `source.harness` is set attempts to firm a terminus citing a policy
- **THEN** the write is refused, because no policy applies to a terminus

#### Scenario: Person firms a terminus
- **WHEN** an act whose `source` carries no harness sets a terminus `firm`
- **THEN** the write is accepted and every intention reaching it is served

### Requirement: Every intention reaches a terminus
An intention that is not a terminus SHALL reach a firm terminus of its own `subject` through its `serves` graph, by any path of `in-order-to`, `for-the-sake-of` and `instance-of` references. Reachability is the test, not the presence of an entry: a chain that ends on a scheduled intention, or on a tentative terminus, is unserved. Generated instances reach a terminus through the recurring intention they are `instance-of`.

The walk SHALL pass through retired intentions. At a link whose target is retired as `superseded`, the walk SHALL continue at the target's `superseded_by`; where a terminus's `superseded_by` is a list, the walk SHALL continue at each successor and SHALL ground if any of them grounds. At a link whose target is retired as any other kind, the walk SHALL continue through the target's own `serves`. A terminus SHALL ground the walk only when it is firm and unretired, so a retired terminus grounds nothing, while a superseded terminus grounds through its successor. A walk that reaches an intention it has already visited through `superseded_by` SHALL end there without grounding; on a list, this applies to each branch separately.

An unretired intention with an `in-order-to` or `instance-of` link to an intention retired as `abandoned` SHALL be reported at warning level, naming the intention and the abandoned end. A link to an intention retired as `fulfilled` SHALL raise no finding.

Under `intentions/0.1` validation reports an unserved intention at warning level, naming the intention and the fix, and a write that would leave the intention it writes unserved is accepted and carries the same finding in its result. Under `intentions/0.2` validation SHALL report an unserved intention as an error, naming the intention and the fix, and a write that would leave the intention it writes unserved SHALL be refused. This refusal SHALL cover only the intention being written. A write to a terminus that leaves its dependents unserved, such as setting it tentative, is not refused by it, and retiring a terminus is governed by Retiring a terminus. A 0.2 reader applies the 0.1 rule to a workspace whose `format` is still `intentions/0.1`.

#### Scenario: Chain ends on a scheduled intention
- **WHEN** A serves B `in-order-to`, B has a window and a duration, and B has no `serves`
- **THEN** validation reports A and B as unserved at warning level

#### Scenario: Chain ends on a tentative terminus
- **WHEN** A serves T `for-the-sake-of`, T has no window, duration or serves, and T is `tentative`
- **THEN** validation reports A as unserved and T as a draft terminus

#### Scenario: Instance reaches through the recurring intention
- **WHEN** an instance carries only `instance-of` to a recurring intention that serves a firm terminus
- **THEN** the instance is served and validation reports nothing

#### Scenario: Another subject's terminus
- **WHEN** Ada's intention serves Priya's terminus `for-the-sake-of` and no terminus of Ada's
- **THEN** validation reports Ada's intention as unserved

#### Scenario: Unserved write under 0.1
- **WHEN** a harness adds an intention with an empty `serves` in a workspace whose `format` is `intentions/0.1` and which holds no terminus
- **THEN** the write is accepted and the result carries the unserved warning naming the intention

#### Scenario: Unserved write under 0.2
- **WHEN** a harness adds an intention with an empty `serves` in a workspace whose `format` is `intentions/0.2` and which holds no terminus
- **THEN** the write is refused, naming the intention and the fix

#### Scenario: Ended arrangement
- **WHEN** a recurring intention serving a firm terminus is retired as `abandoned` and two of its instances are still unretired
- **THEN** both instances are served through it, and each carries a warning naming the abandoned recurring intention

#### Scenario: Fulfilled end
- **WHEN** A serves B `in-order-to`, B serves a firm terminus, and B is retired as `fulfilled` while A is unretired
- **THEN** A is served and validation reports nothing about it

#### Scenario: Superseded reason
- **WHEN** A serves terminus T `for-the-sake-of`, and T is retired as `superseded` with `superseded_by` naming a firm terminus U of the same subject
- **THEN** A is served through U and validation reports nothing about it

#### Scenario: Withdrawal is accepted
- **WHEN** in a workspace whose `format` is `intentions/0.2` the person sets tentative the only firm terminus that A reaches
- **THEN** the write is accepted, and validation reports A as unserved at error level

#### Scenario: Split reason
- **WHEN** A serves terminus T `for-the-sake-of`, and T is retired as `superseded` with `superseded_by: [U, V]`, where U is firm and V is tentative, both termini of A's subject
- **THEN** A is served through U

#### Scenario: Split into drafts only
- **WHEN** A serves terminus T `for-the-sake-of`, T is superseded by `[U, V]`, and both U and V are tentative
- **THEN** A is unserved

#### Scenario: Split then merge
- **WHEN** T is superseded by `[U, V]`, U and V are both superseded by firm terminus W, and A serves T `for-the-sake-of`
- **THEN** A is served through W, and the walk grounds without reporting a cycle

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

### Requirement: Retirement kinds

An intention's `retired.kind` SHALL be one of `fulfilled` (discharged, a positive terminal state), `abandoned` (no longer held, no replacement), or `superseded` (replaced by a specific other intention, in which case `superseded_by` SHALL carry that intention's id). A terminus SHALL admit `abandoned` and `superseded` only, since a practice is never finished, and its `superseded_by` SHALL name a terminus of the same `subject`, or SHALL be a list of two or more distinct termini of the same `subject`, each firm or tentative, sorted by id, recording that one practice was refined into several. A single successor SHALL be written as an id, never as a one-element list. `superseded_by` on an intention that is not a terminus SHALL be a single id. Each kind is final; a retired intention SHALL NOT be edited further except to append acknowledgements.

#### Scenario: Superseded
- **WHEN** an intention is retired with `retired: {kind: superseded, superseded_by: int_C, ...}`
- **THEN** validation requires int_C to exist and reports an error if it does not

#### Scenario: Superseded without target
- **WHEN** an intention is retired with `kind: superseded` and no `superseded_by`
- **THEN** the write is refused

#### Scenario: Fulfilled with reason
- **WHEN** an intention is retired with `kind: fulfilled` and a `reason`
- **THEN** the record carries the reason, a timestamp, and the source of the retiring act, and the intention's version changes

#### Scenario: Fulfilled terminus
- **WHEN** a terminus carries `retired: {kind: fulfilled}`
- **THEN** validation reports an error, and a retirement act naming that kind on a terminus is refused

#### Scenario: Terminus superseded by a scheduled intention
- **WHEN** a terminus is retired as `superseded` with `superseded_by` naming an intention that has a window
- **THEN** the write is refused and validation reports an error

#### Scenario: Terminus split
- **WHEN** a terminus is retired with `retired: {kind: superseded, superseded_by: [int_U, int_V], ...}` and int_U and int_V are termini of its subject
- **THEN** the record is valid, and the terminus's version changes only by `retired.kind`

#### Scenario: List on a plan
- **WHEN** an intention with a window is retired as `superseded` with `superseded_by` a list
- **THEN** the write is refused and validation reports an error

#### Scenario: One-element list
- **WHEN** a terminus carries `superseded_by: [int_U]`
- **THEN** validation reports an error naming the single id as the form

### Requirement: Cycle prevention

A write that would add a `serves` reference closing a cycle SHALL be refused. Validation SHALL detect cycles in the serves graph, regardless of how they arose, and report each strongly-connected component as an error. Every intention in a detected cycle SHALL be treated as unresolvable and SHALL carry a `cycle` flag; intentions outside the cycle SHALL continue to function.

#### Scenario: Write-time refusal
- **WHEN** A serves B and a write attempts to make B serve A
- **THEN** the write is refused with a message naming the cycle

#### Scenario: Cycle by merge
- **WHEN** a merge produces a cycle A → B → A
- **THEN** validation reports an error naming A and B, resolution refuses both, and unrelated intention C still resolves

### Requirement: Reconsideration is triggered by conflict, not by sweep

Whether an existing intention should be reconsidered SHALL be surfaced when a new or changed intention conflicts with it (see Consistency), not by any background expiry mechanism. Intentions have no validity horizon.

#### Scenario: Conflict surfaces reconsideration
- **WHEN** a new firm intention cannot be placed without displacing an existing tentative one
- **THEN** the existing intention is surfaced for reconsideration in the resolution output and is neither retired nor re-placed automatically

### Requirement: Activity vocabulary

`activity` on an intention and each term in `activities` on an availability SHALL be a lowercase kebab-case term. The specification SHALL NOT fix the vocabulary; terms are documented in the workspace conventions file. Matching between `activity` and `activities` SHALL be by exact string equality. An unknown term SHALL NOT be a validation error; validation SHALL report at info level any term used by exactly one object.

#### Scenario: Unknown term accepted
- **WHEN** an intention carries `activity: piano-practice` and no other object uses that term
- **THEN** validation passes and reports the term at info level

#### Scenario: Malformed term
- **WHEN** an intention carries `activity: Deep Work`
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

### Requirement: Policies are termini

A policy is a terminus carrying `auto_select` or `auto_firm`; each SHALL be a condition over an intention being acted on with terms `max_duration` (ISO 8601 duration) and `stability` (`tentative` or `firm`). A condition is satisfied when every term it states holds for the intention. `auto_select` and `auto_firm` SHALL be admitted on termini only; an intention with a window, a duration, or any `serves` entry SHALL NOT carry them, and validation SHALL report an error if it does. These are the only means by which a harness may select a candidate or set `firm` without a person's direct act. A policy's condition applies only while the policy is `firm` and only to intentions that are not termini: no policy SHALL firm a terminus or select for one. A tentative policy is a draft: a harness MAY write one, and until the person firms it by their own act, firming and selection SHALL refuse to act under it, naming the draft and the act that makes it the person's. Setting a firm policy tentative suspends it; retiring it ends it.

#### Scenario: Policy condition met
- **WHEN** a terminus carries `auto_firm: {max_duration: PT30M}` and a harness firms a twenty-minute intention citing it
- **THEN** the write is accepted and the intention carries `firmed_under` naming the terminus

#### Scenario: Policy condition not met
- **WHEN** the same policy exists and a harness attempts to firm a two-hour intention citing it
- **THEN** the write is refused

#### Scenario: Condition on a scheduled intention
- **WHEN** an intention with a `window` is written with `auto_select`
- **THEN** the write is refused and validation reports an error

#### Scenario: Policy cited for a terminus
- **WHEN** a harness attempts to firm a terminus citing a policy whose condition would otherwise be satisfied
- **THEN** the write is refused

#### Scenario: Policy is a draft
- **WHEN** a harness writes a terminus carrying `auto_firm` with `stability: tentative` and then attempts to firm an intention citing it
- **THEN** the firming is refused, and the refusal names the draft policy and the act that firms it

#### Scenario: Policy suspended
- **WHEN** a person sets a firm policy to `tentative`
- **THEN** no harness act is authorised under it until the person firms it again, and what was firmed under it is reported by validation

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

### Requirement: Retiring a terminus
Retiring a terminus SHALL be refused when some unretired intention that reaches a firm terminus before the act would reach none after it, computed by the walk in Every intention reaches a terminus. The refusal SHALL name those intentions and the alternatives: set the terminus tentative to withdraw it, or supersede it with one or more termini, at least one of them firm, to replace or refine it. An intention with another firm ground, the dependents of a tentative terminus, desires serving the terminus, and intentions carrying `firmed_under` naming it SHALL NOT block the act. This refusal SHALL apply under `intentions/0.1` and `intentions/0.2` alike.

A firm terminus SHALL be retired only by an act whose `source` carries no harness. A tentative terminus MAY be retired by an act whose `source` carries a harness only when the terminus's own `source` carries a harness.

#### Scenario: Sole ground
- **WHEN** the person retires as `abandoned` the only firm terminus that an unretired intention A reaches
- **THEN** the act is refused, naming A and the alternatives

#### Scenario: Another ground remains
- **WHEN** A serves firm termini T and U `for-the-sake-of`, and the person retires T as `abandoned`
- **THEN** the act is accepted and A is served through U

#### Scenario: Nothing rests on it
- **WHEN** the person retires a firm terminus that no unretired intention reaches
- **THEN** the act is accepted

#### Scenario: Superseded by a firm terminus
- **WHEN** the person retires the sole ground of A as `superseded` with `superseded_by` naming a firm terminus of the same subject
- **THEN** the act is accepted and A is served through the successor

#### Scenario: Superseded by a draft
- **WHEN** the person retires the sole ground of A as `superseded` with `superseded_by` naming a tentative terminus
- **THEN** the act is refused, naming A

#### Scenario: Harness withdraws its draft
- **WHEN** a harness retires a tentative terminus whose `source` carries a harness
- **THEN** the act is accepted

#### Scenario: Harness retires a firm terminus
- **WHEN** an act whose `source` carries a harness retires a firm terminus
- **THEN** the act is refused, naming the act as the person's

#### Scenario: Split with a firm successor
- **WHEN** the person retires the sole ground of A as `superseded` with `superseded_by: [U, V]`, where U is firm and V is tentative
- **THEN** the act is accepted, A is served through U, and the result reports A at info level as resting on a split terminus

#### Scenario: Split into drafts
- **WHEN** the person retires the sole ground of A as `superseded` with `superseded_by` naming two tentative termini
- **THEN** the act is refused, naming A

### Requirement: Calendar hold

A placed INTENTION with no `parties` MAY carry `external` (`{system: icalendar|jscalendar, uid}`), recording the event written to the person's calendar as a busy hold for its placement. It SHALL be the only link between the intention and that event, with the same shape and meaning as a commitment's `external`. An intention with `parties` SHALL NOT carry `external`: on selection it gets a COMMITMENT, and its hold is the commitment's. `external` SHALL NOT be present without `placement`, and no two intentions SHALL carry the same `system` and `uid`. A write that adds `parties` to an intention carrying `external` SHALL be refused unless the same write clears `external`. A write setting or clearing `external` MAY carry a harness and needs no policy.

A hold SHALL be exported with only: the placement's start and duration, in all-day form for an all-day placement, and as a local time in the zone of its RFC 9557 time-zone suffix when the start carries one (iCalendar `DTSTART;TZID=`, JSCalendar `timeZone`); `placement.location` where it is a URI, written to the location property as for a commitment; the intention's `title` as iCalendar `SUMMARY` or JSCalendar `title`; `TRANSP:OPAQUE` or `freeBusyStatus: busy`, always, since an intention is never transparent; and `STATUS:TENTATIVE` or JSCalendar `status: tentative` for `stability: tentative`, `STATUS:CONFIRMED` or `status: confirmed` for `firm`. No other field SHALL cross the boundary.

On import, an external event whose `system` and `uid` match any intention's `external`, retired or not, SHALL be recognised as that intention's hold and SHALL NOT create a commitment. Recognition prevents the case only from then on: a hold imported as a commitment before it was recognised, by an older importer, or by a merge, leaves an intention and an unretired commitment sharing one `system` and `uid`, which validation SHALL report as a warning (see Validation in Object model). A write that sets `external` to a `system` and `uid` an unretired commitment already carries SHALL be accepted and SHALL report that warning.

A replacing selection SHALL keep `external`, so the same event is moved to the new placement. Retirement SHALL keep `external`. A harness SHOULD release the hold of an intention retired as `abandoned` or `superseded`, and SHOULD leave the hold of one retired as `fulfilled`.

#### Scenario: Hold for a solo placement
- **WHEN** a placement is selected for an intention with no `parties` and a harness writes a busy hold for it to iCalendar
- **THEN** no commitment is created, the intention carries `external: {system: icalendar, uid: <the event's UID>}`, and its version is unchanged

#### Scenario: Hold export shape
- **WHEN** a tentative intention with an all-day placement on 2026-11-10 and `placement.location` of `https://example.org/places/office` is exported as a hold to iCalendar
- **THEN** the event carries `DTSTART;VALUE=DATE:20261110`, a `LOCATION` with that URI, `SUMMARY` set to the title, `TRANSP:OPAQUE` and `STATUS:TENTATIVE`, and no description

#### Scenario: Own hold not imported
- **WHEN** a harness imports from the calendar it wrote a hold to, and the hold's UID matches an intention's `external`
- **THEN** no commitment is created for that event and no `window-clash` arises

#### Scenario: Hold imported before it was recognised
- **WHEN** a harness records `external` on an intention whose hold was imported as a commitment before the import check existed
- **THEN** the write is accepted, the result reports the warning naming the commitment, and the person may retire the commitment as `cancelled` without touching the intention

#### Scenario: Re-selection moves the hold
- **WHEN** a replacing selection is made for a placed intention carrying `external`
- **THEN** the intention carries the new placement and the same `external`

#### Scenario: Intention with parties
- **WHEN** a write sets `external` on an intention with `parties`
- **THEN** the write is refused, naming the commitment as the place for the link

#### Scenario: Gaining parties
- **WHEN** a write adds `parties` to an intention carrying `external` without clearing it
- **THEN** the write is refused

#### Scenario: Abandoned with a hold
- **WHEN** an intention carrying `external` is retired as `abandoned`
- **THEN** it keeps `external`, and the harness releases the hold without writing to the workspace

#### Scenario: Hold exported in its zone
- **WHEN** a placed intention whose `placement.start` is `2026-09-15T10:00:00+10:00[Australia/Melbourne]` is exported as a hold to iCalendar
- **THEN** the event carries `DTSTART;TZID=Australia/Melbourne:20260915T100000` and the intention's version is unchanged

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

### Requirement: Upkeep is not a terminus unless it is kept up for its own sake

A terminus that is a practice SHOULD be something the person keeps doing for its own sake. Two questions test it: whether it could ever be done, and what it is for. Something that is never finished but is kept up for a further reason is upkeep, such as keeping a garden alive for the sake of appreciating nature, and the further reason is the terminus. This is guidance for harnesses: validation SHALL NOT report a terminus for being upkeep.

Where a person says they want to keep something up and has not said what it is for, a harness SHOULD record it as a DESIRE and ask, and SHOULD NOT write it as a terminus before the person answers. The person's answer decides: where they keep it up for its own sake, it is a terminus. Where they cannot say, the desire stands as it is. A want that is not upkeep needs no such question.

Upkeep moves from desire to intention as any want does. Until the person has committed to it and its terminus is firm it SHOULD be held as a DESIRE, which MAY serve a draft terminus. From then on it is an INTENTION serving the terminus `for-the-sake-of`, and what is done for it serves it `in-order-to`. It needs no `duration` or `window` of its own.

#### Scenario: Upkeep with a further reason
- **WHEN** a person says "I want to keep the garden alive" and, asked what it is for, answers that they care about being out in nature and mean to keep that up
- **THEN** a conforming harness leaves a tentative terminus such as "Appreciating nature" and a desire for the garden serving it, and no terminus for the garden

#### Scenario: Kept up for its own sake
- **WHEN** the person answers that gardening is the point and they would do it for nothing else
- **THEN** a conforming harness drafts a terminus for it, tentative until the person firms it

#### Scenario: No answer
- **WHEN** the person does not say what the upkeep is for
- **THEN** the desire stands with an empty `serves`, no terminus is written, and validation reports nothing

#### Scenario: Upkeep taken on
- **WHEN** "Appreciating nature" is firm, the person has committed to keeping the garden alive, and they mean to water the plants on Saturday
- **THEN** the garden is an intention serving the terminus `for-the-sake-of`, the watering serves the garden `in-order-to`, and both are served

#### Scenario: Upkeep already filed as a terminus
- **WHEN** the person finds that their firm terminus "Keeping the garden alive" is for "Appreciating nature", firms the latter, and retires the former as `superseded` by it
- **THEN** every intention that reached the former is served through the latter, and the garden may be written again as an intention serving it

#### Scenario: Validation does not judge
- **WHEN** a workspace holds a firm terminus titled "Keeping the garden alive"
- **THEN** validation reports nothing about its title

