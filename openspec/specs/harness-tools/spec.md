# Harness Tools

## Purpose

Defines the reference tool set through which a harness reaches an implementation: one tool per operation, named after the verb, with the standing DKF gives its names. The names are a reference and an implementation may use others; one that exposes a listed name keeps its semantics, so that a skill written against one implementation works against another. The four semantics stated here are where the format's rules (resolution ranks and never chooses, a harness may draft but not firm without a policy, a party's status is theirs alone) meet a tool call.
## Requirements
### Requirement: The reference tool set and its standing
The specification SHALL name a reference set of tools, one per operation, grouped by the object acted on and named after the verb: `desire_add`, `desire_edit`, `desire_adopt`, `desire_retire`, `desire_show`, `desire_list`; `intention_add`, `intention_edit`, `intention_firm`, `intention_retire`, `intention_show`, `intention_list`; `availability_add`, `availability_renew`, `availability_supersede`, `availability_retire`, `availability_list`; `commitment_accept`, `commitment_decline`, `commitment_cancel`, `commitment_show`, `commitment_list`; `occurrences`, `generate` (for `intentions/0.1` and `intentions/0.2` workspaces only), `resolve`, `select`, `unresolved`, `check`, `acknowledge`, `bounds`, `validate`, `workspace_status`. These names are a reference, not a requirement: an implementation MAY expose its operations under other names. An implementation that exposes a listed name SHALL keep that tool's semantics and accept its parameters as the specification states them, so that a skill or prompt written against one implementation works against another.

#### Scenario: Names differ, nothing is bound
- **WHEN** an implementation exposes a tool called `add_intention` with different parameters
- **THEN** nothing in this capability applies to it

#### Scenario: A listed name is exposed
- **WHEN** an implementation exposes a tool called `select`
- **THEN** it SHALL behave as the `select` requirement below states, whatever else it does

#### Scenario: desire_adopt is exposed
- **WHEN** an implementation exposes a tool called `desire_adopt`
- **THEN** it SHALL write the intention first and the desire's `adopted` retirement second, return both ids, refuse a desire already retired, and refuse a bare adoption, one whose desire serves nothing and which supplies neither `duration` nor `window`, naming what is missing

#### Scenario: desire_retire is exposed
- **WHEN** an implementation exposes a tool called `desire_retire`
- **THEN** it SHALL accept `abandoned` and `superseded` and SHALL refuse `adopted`

### Requirement: Parameters are typed after the format's structures
Tool parameters SHALL use the format's own structures: a window is `{calendar, clock, relative: {target, relation, gap: {min, max}}}` with every part optional, a duration is an ISO 8601 string or `{nominal, min, max}`, `serves` is a list of `{id, role}`, `source` is `{author, harness, model}`, and identifiers are the prefixed ids the format defines. A tool's result SHALL be the same as the implementation's non-interactive output for the corresponding verb.

#### Scenario: A window passed to a tool
- **WHEN** `intention_add` receives `window: {calendar: "2026-W39", clock: "09:00/12:00"}`
- **THEN** the written object's `window` is exactly that, and the result equals what the verb would print with `--json`

### Requirement: select is the recorded act; resolve chooses nothing
`resolve` SHALL rank candidates and write nothing. `select` SHALL take exactly one of a person's `candidate` index or a harness's `policy` id, SHALL refuse a call carrying both or neither, and SHALL write the RESOLUTION record, the placement, and a commitment when parties are involved. A `policy` SHALL be honoured only where it names a firm terminus of the subject carrying `auto_select` whose condition the intention satisfies; a tentative policy is refused, and the refusal names it and the act that firms it.

#### Scenario: Both given
- **WHEN** `select` is called with both `candidate` and `policy`
- **THEN** the call is refused as a usage error and nothing is written

#### Scenario: Policy not satisfied
- **WHEN** `select` is called with a `policy` whose `auto_select` condition the intention does not satisfy
- **THEN** the call is refused and nothing is written

#### Scenario: Policy is a draft
- **WHEN** `select` is called with a `policy` whose `stability` is `tentative`
- **THEN** the call is refused, nothing is written, and the error names the draft and the act that firms it

### Requirement: intention_firm refuses a harness without a policy
`intention_firm` SHALL refuse a call whose `source` carries a harness unless `policy` names an active, firm terminus of the subject carrying `auto_firm` whose condition the intention satisfies, and SHALL then write `firmed_under`. A call whose `source` carries no harness SHALL firm by the person's own act and leave `firmed_under` absent. When the intention being firmed is itself a terminus, `intention_firm` SHALL refuse any call that names a `policy` and SHALL refuse any call whose `source` carries a harness, so that a terminus is firmed only by the person.

#### Scenario: Harness without policy
- **WHEN** `intention_firm` is called with `source.harness` set and no `policy`
- **THEN** the call is refused and the intention stays tentative

#### Scenario: Terminus under a policy
- **WHEN** `intention_firm` is called on a terminus with `policy` set
- **THEN** the call is refused, whatever the policy's condition

#### Scenario: Policy is a draft
- **WHEN** `intention_firm` is called with `source.harness` set and `policy` naming a tentative terminus carrying `auto_firm`
- **THEN** the call is refused and the error names the draft policy and the act that firms it

### Requirement: Party status tools take no policy
`commitment_accept` and `commitment_decline` SHALL take no `policy` parameter and SHALL set only the named party's own status. A party SHALL default to the workspace's subject; a workspace with no default subject SHALL require `party`. Nothing SHALL infer a status: the tools record what the person said.

#### Scenario: Declining as the subject
- **WHEN** `commitment_decline` is called with only `id` in a workspace with a default subject
- **THEN** the subject's own entry becomes `declined` and every other entry is unchanged

### Requirement: unresolved lists what still awaits a placement, and why
`unresolved` SHALL list every unretired intention that has no placement and could take one: not a terminus, not a recurring intention, not a dormant instance of a habit, and not an intention that only holds others together. Under `intentions/0.3` it SHALL also list every derived occurrence in view, identified by its address, and SHALL NOT list a derived occurrence whose window has passed. Each entry SHALL carry a status derived from a dry resolution: `ready` with the candidate count and best rank, `blocked` on a relational target without a placement, `no_candidates` with the resolver's reason, `incomplete` when duration or window is missing, or `unresolvable` when the serves graph or the object prevents resolution. It SHALL write nothing.

An intention only holds others together when it has neither `duration` nor `window`, at least one unretired intention serves it `in-order-to`, and it is not in a `serves` cycle. A recurring intention counts as serving it. An `in-order-to` link whose target is retired as `superseded` SHALL be followed through `superseded_by`. An intention with only one of the two fields, or with neither and served by no unretired intention, SHALL be listed as `incomplete`. This SHALL apply whatever the workspace's `format`.

#### Scenario: A blocked intention
- **WHEN** an intention's window carries a relational anchor whose target has no placement
- **THEN** `unresolved` reports it as `blocked` and names the target

#### Scenario: Nothing carried
- **WHEN** every placeable intention has a placement
- **THEN** `unresolved` returns an empty list and a count of zero

#### Scenario: A habit asks nothing
- **WHEN** the only unplaced intentions in a workspace are instances of a recurring intention carrying `habit`
- **THEN** `unresolved` returns an empty list and a count of zero

#### Scenario: Derived occurrences are carried
- **WHEN** a daily recurring intention began three months ago, has no instances, and `resolver.horizon` is `P4W`
- **THEN** `unresolved` lists its occurrences in the coming four weeks and none from before `now`

#### Scenario: An intention that holds others together
- **WHEN** "Keep the garden alive" has neither duration nor window, and a recurring "Water the plants" serves it `in-order-to`
- **THEN** `unresolved` does not list the garden

#### Scenario: Nothing serves it any more
- **WHEN** the only intention serving "Keep the garden alive" is retired
- **THEN** `unresolved` lists the garden as `incomplete`

#### Scenario: An end the person means to place
- **WHEN** "Board pack out" has a window and no duration, and another intention serves it `in-order-to`
- **THEN** `unresolved` lists it as `incomplete`

#### Scenario: The end was superseded
- **WHEN** "Water the plants" serves an intention retired as `superseded` by "Keep the garden alive", which has neither duration nor window
- **THEN** `unresolved` does not list the garden

#### Scenario: Two that serve each other
- **WHEN** a merge leaves two intentions, each with neither duration nor window, serving each other `in-order-to`
- **THEN** `unresolved` lists both

### Requirement: intention_edit sets habit only by the person's act
`intention_edit` SHALL refuse a call that sets `habit` to true when its `source` carries a harness, whatever `policy` it names, and SHALL name the act as the person's. It SHALL accept a call that clears `habit` from any source.

#### Scenario: Harness habituates
- **WHEN** `intention_edit` is called with `source.harness` set and `habit: true` on a recurring intention
- **THEN** the call is refused and the intention is unchanged

#### Scenario: Harness reverts
- **WHEN** `intention_edit` is called with `source.harness` set and clears `habit`
- **THEN** the call is accepted and the intention's version changes

### Requirement: intention_retire guards termini
`intention_retire` SHALL refuse, on a terminus, the kind `fulfilled`; `superseded` with a `superseded_by` that is not a terminus of the same subject, or a list containing anything but two or more distinct termini of the same subject; any retirement that would leave a served intention with no firm terminus, naming those intentions and the alternatives of setting the terminus tentative or superseding it with one or more termini, at least one of them firm; and a call whose `source` carries a harness, unless the terminus is tentative and its own `source` carries a harness. `superseded_by` SHALL accept an id or a list of ids. A list SHALL be refused on anything but a terminus. A result that leaves dependents resting on a split terminus SHALL carry the info finding for each of them.

#### Scenario: Refusal names what rests on it
- **WHEN** `intention_retire` is called on the sole firm terminus of two unretired intentions with `kind: abandoned`
- **THEN** the call is refused, naming both intentions, `intention_edit` to set the terminus tentative, and supersession

#### Scenario: Harness and a person's draft
- **WHEN** `intention_retire` is called with `source.harness` set on a tentative terminus whose own `source` carries no harness
- **THEN** the call is refused

#### Scenario: Split through the tool
- **WHEN** `intention_retire` is called by the person on a terminus with `kind: superseded` and `superseded_by: [int_U, int_V]`, int_U firm
- **THEN** the retirement is written with the list sorted by id, and the result names each dependent left resting on the split

#### Scenario: List on a non-terminus
- **WHEN** `intention_retire` is called on an intention with a window and `superseded_by` a list
- **THEN** the call is refused

### Requirement: occurrences lists what the rule yields

`occurrences` SHALL list the occurrences of recurring intentions, derived and materialised, over the default view or a range the caller supplies, optionally for named recurring intentions. Each entry SHALL carry the recurring intention's id, the `occurrence`, the computed window, and the instance's id where one exists. It SHALL write nothing. `intention_list` SHALL list only intentions that have files.

#### Scenario: Mixed listing
- **WHEN** a weekly recurring intention has one placed instance and three untouched occurrences in the horizon
- **THEN** `occurrences` returns four entries, one of them with an instance id, and `intention_list` returns the recurring intention and the one instance

### Requirement: An occurrence address is accepted where an intention id is

Under `intentions/0.3`, a tool in the reference set that takes the id of an intention to act on, resolve, show, or refer to SHALL also accept an occurrence address, written `<recurring id>@<occurrence>`. A write through an address SHALL return the id of the instance it wrote or acted on. An address SHALL NOT be written to any file.

#### Scenario: Skip by address
- **WHEN** `intention_retire` is called with `int_R@2026-09-15` and `kind: abandoned`, where `int_R` stands for a full id and yields that day
- **THEN** an instance is written with that retirement and the result carries its id

#### Scenario: Show by address
- **WHEN** `intention_show` is called with the address of an untouched occurrence
- **THEN** its derived fields and version are returned, marked as having no file, and nothing is written

