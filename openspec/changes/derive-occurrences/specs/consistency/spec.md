## ADDED Requirements

### Requirement: Derived occurrences are checked like unplaced instances

Under `intentions/0.3`, the check SHALL include the derived occurrences in view wherever it considers unplaced intentions. A flag whose subject or counterpart is a derived occurrence SHALL identify it by its recurring intention and `occurrence` in place of an id, and its `counterpart_version` SHALL be the projection hash the occurrence would have if materialised unchanged. The check SHALL write nothing.

Acknowledging a flag whose subject or counterpart is a derived occurrence SHALL materialise each such occurrence in the same act, and the stored acknowledgement SHALL name the counterpart by its id. Materialising an occurrence unchanged SHALL NOT lapse or alter any acknowledgement.

#### Scenario: Inconsistency with an occurrence
- **WHEN** an unplaced intention and a derived occurrence each fit the subject's single three-hour occasion alone but not together
- **THEN** both are reported under `intention-inconsistency`, the occurrence identified by its recurring intention and date, and no file is written

#### Scenario: Acknowledging it
- **WHEN** the person acknowledges that flag on the unplaced intention
- **THEN** the occurrence is written as an instance, the acknowledgement's `counterpart` is its id and its `counterpart_version` is its version, and the flag is suppressed
