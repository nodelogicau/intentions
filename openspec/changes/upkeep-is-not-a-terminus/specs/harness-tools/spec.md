## MODIFIED Requirements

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
