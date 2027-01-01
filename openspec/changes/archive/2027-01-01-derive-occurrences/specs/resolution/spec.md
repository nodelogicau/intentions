## ADDED Requirements

### Requirement: Derived occurrences resolve without being written

Under `intentions/0.3`, resolution SHALL accept a derived occurrence, identified by its recurring intention and `occurrence`, as demand on the same terms as an unplaced instance, and SHALL write nothing. It SHALL refuse an occurrence the rule does not yield and one whose recurring intention is retired or carries `habit`, and SHALL report the reason. Selecting a candidate for a derived occurrence SHALL write the instance, its placement, the RESOLUTION record and any commitment as one act.

#### Scenario: Resolve a derived occurrence
- **WHEN** resolution is asked for the occurrence 2026-09-15 and supply exists that day
- **THEN** ranked candidates are returned and no instance exists

#### Scenario: Multi-party occurrence selected
- **WHEN** a person selects a candidate for a derived occurrence of a recurring intention with one counterparty
- **THEN** an instance, a resolution record naming it, and a commitment with both parties at `tentative` are written together

#### Scenario: Habit
- **WHEN** resolution is asked for an occurrence of a recurring intention carrying `habit`
- **THEN** it is refused, naming the habit
