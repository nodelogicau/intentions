## MODIFIED Requirements

### Requirement: Cadence borrows RRULE grammar

Where an object carries a `cadence`, it SHALL be an iCalendar RRULE expression (RFC 5545 section 3.3.10) using only its date-level parts. `BYHOUR`, `BYMINUTE`, and `BYSECOND` SHALL NOT be admitted: time of day is expressed by the window's `clock` anchor and nowhere else. An object carrying `cadence` SHALL have a window with a calendar anchor. The rule SHALL expand from a seed: the first local day of the calendar anchor's lower bound, or, when that bound is open (`../X`), the first day of the expansion horizon the caller supplies. Under `intentions/0.3` an INTENTION carrying `cadence` SHALL NOT have an open lower bound, so that its occurrences do not depend on when they are computed; the open form remains admitted on an AVAILABILITY. `WKST` SHALL default to `MO` unless the rule states otherwise. Cadence SHALL express only a generating pattern; exception handling (RDATE, EXDATE, RECURRENCE-ID) SHALL NOT be used, because a skipped occurrence is represented by a retired instance.

#### Scenario: Weekly cadence
- **WHEN** a standing intention carries `cadence: FREQ=WEEKLY;BYDAY=TU`
- **THEN** each Tuesday is an occurrence

#### Scenario: Seed from the anchor
- **WHEN** an object carries `cadence: FREQ=WEEKLY` and `window.calendar: 2026-09-16/2026-12`
- **THEN** the rule expands from Wednesday 16 September 2026 and every occurrence is a Wednesday

#### Scenario: Seed from the horizon
- **WHEN** an availability carries `cadence: FREQ=MONTHLY` and `window.calendar: ../2026-12`, and expansion runs over a horizon starting 2026-09-10
- **THEN** the rule expands from 10 September and occurrences fall on the tenth of each month

#### Scenario: Cadence without a calendar anchor
- **WHEN** an object is written with `cadence` and a window carrying only a `relative` anchor
- **THEN** the write is refused and validation reports an error

#### Scenario: Sub-day part rejected
- **WHEN** an object is written with `cadence: FREQ=WEEKLY;BYDAY=TU;BYHOUR=9`
- **THEN** the write is refused and validation reports an error naming `clock` as the place for time of day

#### Scenario: Recurring intention with an open start
- **WHEN** an intention is written in a 0.3 workspace with `cadence: FREQ=WEEKLY;INTERVAL=2` and `window.calendar: ../2026-12`
- **THEN** the write is refused, naming a start date as the fix
