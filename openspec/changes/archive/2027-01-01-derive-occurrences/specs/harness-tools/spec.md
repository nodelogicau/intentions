## ADDED Requirements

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

## MODIFIED Requirements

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

### Requirement: unresolved lists what still awaits a placement, and why
`unresolved` SHALL list every unretired intention that has no placement and could take one: not a terminus, not a recurring intention, and not a dormant instance of a habit. Under `intentions/0.3` it SHALL also list every derived occurrence in view, identified by its address, and SHALL NOT list a derived occurrence whose window has passed. Each entry SHALL carry a status derived from a dry resolution: `ready` with the candidate count and best rank, `blocked` on a relational target without a placement, `no_candidates` with the resolver's reason, `incomplete` when duration or window is missing, or `unresolvable` when the serves graph or the object prevents resolution. It SHALL write nothing.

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
