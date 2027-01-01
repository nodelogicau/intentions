# Intentions Format

An open format for what a person means to do with their time: intentions with
a duration and a window rather than a slot, availability as the supply those
intentions draw on, and commitments only where another party is involved.
Designed to be written and read by AI harnesses, reviewed by people through
git, and to compose with iCalendar and with the Dialectical Knowledge Format
by reference rather than by shared schema.

**[intentions.fyi](https://intentions.fyi)** — a visual introduction for
practitioners.

---

## The Problem

Every mainstream calendar format models time the same way: a homogeneous
sequence of interchangeable slots, each with a start and an end, into which
events are placed. iCalendar's `DTSTART`/`DTEND`, JSCalendar's `start`/
`duration`, and every scheduling assistant built on them share this picture.
It is the right picture for the moment two people must meet, and the wrong
picture for nearly everything before that moment.

Before a meeting is fixed, what a person actually has is not a slot. It is
something like *ninety minutes on the budget, sometime this week, before the
board pack goes out*. The duration is known, the window is known, the reason
is known, and the slot is not. A slot-based calendar has no way to hold that
without inventing a slot, which is why the tentative block appears on Tuesday
at two, gets moved four times, and ends up telling nobody anything.

Heidegger called the homogeneous-slot picture *clock time*: a levelled-off
succession of now-points, derivative of a more basic experience in which every
time is dated by what it is for and stretched across a span. Bratman, from a
different tradition, described intentions as partial plans: future-directed,
conduct-controlling, resistant to casual reconsideration, filled in
incrementally, and required to be consistent with each other. Neither picture
has a representation in any calendar format. Both are what a person is doing
when they plan.

The second problem is authorship. The same calendar can be the scaffold of a
person's own resolve or an accretion of other people's claims on their time,
and the artifact looks identical either way. A format that cannot say who
authored a commitment cannot help a person tell the difference.

The third problem is deliberation. A person who notices everything can find
that every reason has a further reason behind it. Dostoyevsky's underground
man, asking where his primary causes are, finds that each draws after it
another still more primary, and so on to infinity, and the fruit of so much
consciousness is inertia. Bratman's answer is that this is what intentions
are for: a settled plan spares a limited agent from deliberating again, so
that attention can rest on what is in front of them. That works only if what
is settled is held somewhere the person trusts, ends at a reason the person
has chosen to rest on, and comes back only when something actually conflicts
with it. A calendar holds the slot and none of the rest, and a passing want
has nowhere to go at all, so the rest is held in the head.

---

## The Approach

The format replaces the slot with a triad: a **DURATION** (how long), a
**WINDOW** (within what bounds, expressed as the person expressed it and kept
that way however early a slot is taken), and an **INTENTION** (what this is
for, as a graph of in-order-to references that terminates in a standing
practice the person chooses to keep up). Recurrence lives on the
intention, not the window: a weekly one-to-one is a recurring intention whose
occurrences are computed from its rule, and an occurrence becomes an object
with its own life when someone acts on it.

**AVAILABILITY** is the supply side: a standing statement that some particular,
a person or a room or a piece of equipment, has capacity of a kind within a
window. It is assertive where intention is commissive, so it is a different
object with a different lifecycle, including a validity horizon after which it
must be reconfirmed.

**RESOLUTION** matches an intention's demand against the availability of every
required particular and produces a ranked set of candidate placements, ordered
by how much existing intention each would disturb. It never chooses. Selection
is a recorded act by the person, or by a policy the person holds.

**COMMITMENT** is the interpersonal object: parties, a placement, a deontic
status per party that only that party's act may change, and its link to an
external iCalendar or JSCalendar object. A commitment arises either from a
resolution, in which case it is consistent by construction, or by import, in
which case it is expected to clash with what the person meant and the clash is
surfaced as a flag. Flags are never decisions.

Everything is a YAML file in a git repository. Objects are live state edited in
place; the events that happen to them (resolution, acknowledgement, retirement)
are append-only records. Every object and record says who wrote it. A
retrospective account of what actually happened is not this format's job,
and neither is what a person comes to believe about it. Other formats can
hold those: what happened in [episodes](https://github.com/nodelogicau/episodes),
and what a person takes it to show in DKF, whose claims may cite any object
here by id and version. This format cites neither and needs neither.

---

## Conformance

The key words MUST, MUST NOT, SHOULD, SHOULD NOT and MAY are to be interpreted
as described in [BCP 14](https://www.rfc-editor.org/info/bcp14)
([RFC 2119](https://www.rfc-editor.org/rfc/rfc2119),
[RFC 8174](https://www.rfc-editor.org/rfc/rfc8174)) when, and only when, they
appear in all capitals.

[Core Object Types](#core-object-types), [Object Model](#object-model),
[Consistency](#consistency), [Versioning](#versioning) and
[File Layout](#file-layout) are normative, except
[Composition by reference](#composition-by-reference) and any passage marked
informative. [Reference Tool Set](#reference-tool-set) is normative for an
implementation that exposes a tool under a name it lists, and only for that
implementation. Every other section is informative.

This specification is complete on its own. A writer, reader, resolver or
validator conforms by implementing the normative sections alone, with no DKF
or episodes code, data or workspace. No field's value must be another
format's identifier, and nothing here constrains how another format is
written or used. Where the normative text names a sibling format, it is
marked informative or gives an example of a value it has already defined in
its own terms.

---
## Core Object Types

The format defines four object types, DESIRE, INTENTION, AVAILABILITY, and
COMMITMENT, which are live state and are edited in place; three record types,
RESOLUTION, ACKNOWLEDGEMENT, and RETIREMENT, which are events about objects
and are append-only; and three embedded values, DURATION, WINDOW, and
PLACEMENT, which have no identity of their own. Everything else is
implementation.

A **particular** is anything identified by a URI that an object is about or
involves: a person, a room, a piece of equipment. A particular need not exist
in any registry or workspace, and resolving its URI is outside this format.
(Informative: DKF uses the same word for the things its claims are about, so a
URI can name the same thing in both; nothing here requires it.)

### Identifiers

Every object and standalone record id is `<prefix>_` followed by a lowercase
canonical UUID version 7 ([RFC 9562](https://www.rfc-editor.org/rfc/rfc9562)):

| Prefix | Type |
|---|---|
| `des_` | desire |
| `int_` | intention |
| `avl_` | availability |
| `cmt_` | commitment |
| `res_` | resolution record |

Embedded records (acknowledgement, retirement) and embedded values carry no
id. UUIDv7 is time-ordered, so a listing of a month's directory is a
chronological log. Implementations MUST mint with a monotonic counter so that
ids created within the same millisecond still sort in creation order. Ids are
immutable and remain resolvable for the life of the workspace, including after
retirement.

### Field order

The order in which fields are shown for each type below is that type's
canonical order, and `version` always comes second, after `id`. Writers emit
fields in that order; readers MUST accept any order and MUST NOT reject a file
for its arrangement. Fields an implementation adds beyond this specification
are written after all specified fields. Lists of strings (`location`,
`activities`, an intention's `parties`, `displaced`) are block sequences,
sorted as in the projection; small records (`serves` entries, ranged
durations, `gap`, policy conditions) are flow mappings; multi-line prose is a
literal block scalar; everything else is block style. A boolean equal to its
documented default is omitted. Canonical order and style are what make two
implementations produce byte-identical files for identical state, which is
what makes a workspace reviewable as a diff.

### Source and timestamp

Every object and record carries a `source` block and a `timestamp`:

```yaml
source:
  author: https://example.com/people/ada   # who this is on behalf of
  harness: claude                          # optional: the agent harness
  model: claude-fable-5-1                  # optional: the model
timestamp: 2026-09-04T09:12:00Z            # assertion time, RFC 3339 UTC
```

`author` is required on an intention and on an availability. Both are speech
acts, one commissive and one assertive, and a speech act with no speaker is
not one. A harness alone can observe; it cannot intend. On records, `source`
says which hand performed the act, which is distinct from whose will it
expressed (see `selector` under RESOLUTION).

Source is not bookkeeping here. The founding observation of this format is
that the same schedule is a person's own resolve or an imposition depending on
who authors it. `source` is the only field that lets the format tell those
apart, and it is why a harness may draft an intention but may not make it
`firm` without a policy the person holds.

On a record the timestamp is the time of the act. On an object it is the
time of the object's last write: each edit is a new assertion, and the
history is git's; creation time is carried by the id. The timestamp may
precede the minting instant embedded in the id, and consumers MUST NOT
require the two to agree. Neither `source` nor `timestamp` is part of any
scheduling projection: correcting who wrote something or when does not
change what it clashes with.

The person's own act is recorded by two conventions, one per kind of file.
On a live object, the absence of an authorising policy means the person
acted: `firmed_under` is absent when the person firmed. On a record, the
actor is always written, `selector: person` when the person selected,
because a record is read on its own and absence there would be silence.

### `DESIRE`

A want the person has expressed and not yet committed to. Desire is the rung
below intention in the ladder desire, intention, commitment: a world-to-mind
pro-attitude, not a commissive act, so it is free to conflict with other
desires, is never resolved, is checked against nothing, and need not say what
it is for. It is where a passing remark goes until the person either adopts
it into an intention, which costs a why, or lets it go.

```yaml
id: des_01a06d0e-2b1c-7f4a-9e6d-3c5a7b9d1e2f
version: sha256:4f1e…9a07
subject: https://example.com/people/ada
title: Sort out the accountant
description: |
  Mentioned in passing on the way out of the board meeting.
activity: admin
serves:
  - {id: int_01a05a00-1111-7000-8000-000000000001, role: for-the-sake-of}
source:
  author: https://example.com/people/ada
  harness: claude
  model: claude-fable-5-1
timestamp: 2026-09-04T17:40:00Z
```

Fields, in canonical order:

| Field | Required | Meaning |
|---|---|---|
| `id` | yes | |
| `version` | yes | The projection hash. |
| `subject` | yes | URI of the particular whose desire this is. Applied from `defaults.subject` when the caller omits it, as for an intention. |
| `title` | yes | Prose. |
| `description` | no | Prose. |
| `activity` | no | A term from the workspace's activity vocabulary, kept as a hint and carried onto the intention on adoption. |
| `location` | no | URIs, kept as a hint and carried onto the intention on adoption. |
| `parties` | no | URIs of other particulars the want involves, kept as a hint and carried onto the intention on adoption. |
| `serves` | yes | Outbound references, possibly empty, with role `for-the-sake-of` only, each to a terminus of the same subject. The terminus may be tentative: a draft want may point at a draft terminus, and nothing rests on either. |
| `reference` | no | Informal pointer to any record outside this format, as a URI or other string, such as a DKF claim id; never resolved by validation. |
| `source` | yes | Who wrote it. |
| `timestamp` | yes | Assertion time. |
| `retired` | no | The appended record; see below. |

A desire carries none of what makes an intention an intention: no
`duration`, no `window`, no `stability`, no `cadence`, no policy condition,
no placement, no acknowledgements. Validation reports any
of them on a desire as an error. It carries no strength or priority either,
for the reason severity is kept off flags: a number there would launder
social force into something that sorts.

**Exemptions.** Resolution never reads a desire. Consistency checks nothing
against one and reports no flag on one. `unresolved` does not list desires.
The rule that every intention reaches a terminus does not apply to them, so
an empty `serves` is fine, and a desire that names a terminus is simply
better prepared for adoption. Two desires may contradict each other in any
way without any finding; that is what makes them desires.

**Adoption.** A desire is retired with `kind` `abandoned`, `superseded`
(with `superseded_by` naming another desire), or `adopted`. Adopting writes a
new intention carrying the desire's subject, title, description, serves,
reference, activity, location and parties, plus the duration and window the
plan now has, with `stability: tentative` and the adopting act's `source`;
then the
desire is retired with `adopted_as` naming that intention, required when and
only when the kind is `adopted`. The intention is the record of the adoption;
nothing else is written. Adopting a retired desire is refused, and so is
adopting into a terminus: where the desire serves nothing and the act supplies
neither duration nor window, the intention it would write is a terminus titled
as an errand, and the act is refused naming what is missing, a why or a when.
An adopted want is a plan; a terminus is declared, not adopted. This refusal is
not subsumed by the rule that every intention reaches a terminus, because a
terminus is exempt from that rule, so it stands in every revision. A harness
may still draft a terminus through the ordinary intention write, which is a
different act with a different meaning. Retiring a desire as `adopted` by
hand is refused too, since only adoption writes the intention the pointer
must name; `superseded_by` on a desire names another desire. A harness may
record a desire on the person's word, as it records a decline, and may adopt
one, since adopting is drafting an intention; the result is tentative and
subject to every rule an intention is subject to, including the unserved
warning where its terminus is still a draft, which is the moment to ask the
person to firm the terminus.

**Projection.** `subject`, `serves`, `retired.kind`. A desire is mostly prose,
and its version changes only on adoption, abandonment, or a change of
terminus.

### `INTENTION`

What a person means to do. It involves no other party; when it must interlock
with someone else it produces a COMMITMENT through resolution.

```yaml
id: int_01a06d10-4c2e-7a91-b3f0-2d8e1a7c5b44
version: sha256:7c3a…d18e
subject: https://example.com/people/ada
title: Draft the Q4 budget narrative
description: |
  Two focused sessions should be enough; the numbers are already in.
duration: PT90M
window:
  calendar: 2026-W37
  relative:
    target: int_01a06cf2-8e11-7b3a-9c7d-4f0a2b6e8d13
    relation: FINISHTOSTART
    gap: {min: P0D, max: P3D}
stability: tentative
activity: deep-work
location:
  - https://example.com/places/home
serves:
  - {id: int_01a06cf2-8e11-7b3a-9c7d-4f0a2b6e8d13, role: in-order-to}
  - {id: int_01a05a00-1111-7000-8000-000000000001, role: for-the-sake-of}
source:
  author: https://example.com/people/ada
  harness: claude
  model: claude-fable-5-1
timestamp: 2026-09-04T09:12:00Z
acknowledgements: []
```

Fields, in canonical order:

| Field | Required | Meaning |
|---|---|---|
| `id` | yes | |
| `version` | yes | The projection hash. |
| `subject` | yes | URI of the particular whose intention this is. Applied from `defaults.subject` in `intentions.yaml` when the caller omits it; a workspace without a default requires it explicitly. |
| `title` | yes | Prose. |
| `description` | no | Prose. |
| `duration` | no | A DURATION. Required before the intention can be resolved. |
| `window` | no | A WINDOW. Required before the intention can be resolved. |
| `stability` | yes | `tentative` or `firm`. |
| `firmed_under` | no | The policy under which a harness set `firm`: an active, firm terminus of the subject carrying `auto_firm`. Required whenever `stability` is `firm` and `source` carries a harness; absent when a person firmed by their own act. |
| `activity` | no | A term from the workspace's activity vocabulary, matched against availability `activities`. |
| `location` | no | URIs at one of which this must happen. Absent means anywhere. |
| `parties` | no | Bare URIs of other particulars whose availability must be satisfied, where the workspace tracks it. A different shape from a commitment's `parties`, which carry a status. |
| `serves` | yes | Outbound references, possibly empty: `{id, role}` with role `in-order-to`, `for-the-sake-of`, or `instance-of`. |
| `cadence` | no | An RRULE. Makes this a recurring intention; the window must then carry a calendar anchor. |
| `habit` | no | On recurring intentions only: `true` when the person holds it as habit. Default `false`, omitted. |
| `occurrence` | no | On instances only: the EDTF granule the cadence produced. It is the key an instance stands in for, and stays as it is when the window moves. |
| `placement` | no | A PLACEMENT, written only by resolution. |
| `external` | no | `{system: icalendar or jscalendar, uid}`. On a placed intention with no `parties` only: the link to the busy hold written for its placement (see Calendar hold). |
| `preference` | no | `earliest`, `latest`, `adjacent`, or `spread`. |
| `auto_select`, `auto_firm` | no | On termini only: policy conditions. |
| `reference` | no | Informal pointer to any record outside this format, as a URI or other string, such as a DKF claim id; never resolved by validation. |
| `source`, `timestamp` | yes | |
| `acknowledgements` | yes | Append-only list, possibly empty. |
| `retired` | no | At most one RETIREMENT record. |

**Stability.** A firm intention is costly to reconsider; a tentative one is
cheap. Resolution ranks candidate placements by that cost. `firm` may be set
only by an act whose `source` carries no `harness`, or by a harness acting
under a policy of the subject whose `auto_firm` condition the intention
satisfies, in which case the write sets `firmed_under` to that policy's id.
The field is provenance, like `source`, and is outside the projection; it is
required whenever a firm intention's `source` carries a harness, so that
validation can tell an authorised firming from a forged one after the fact.
Whether the condition held is checked at write time only, since the intention
may legitimately change afterwards; that the policy is firm is checked both
then and by validation afterwards, because a live intention's firmness rests
on the policy now. A person who withdraws a policy withdraws what rested on
it: every intention firmed under it is in error until the person re-firms it
by their own act or sets it tentative. A harness may draft; it may not resolve
on the person's behalf.

**The serves graph.** `in-order-to` links an intention to another it is a
means to. `for-the-sake-of` links an intention to its terminus: an intention
with no window, no duration, and no outbound references, such as *following
through*, which may carry an informal `reference` to a record of what the
person holds about what they keep doing. Where this text says *standing
intention* it means a terminus, never a recurring one. `instance-of` links an
instance to the recurring intention it is an occurrence of. The graph is
directed and acyclic but not a tree: an intention may serve several ends and
several may converge on one. Only these three roles are admitted; temporal
relations belong to WINDOW, never to `serves`. A desire takes part in the
graph only at its top: it may serve a terminus `for-the-sake-of`, tentative or
firm, and is not grounded by it.

Every intention that is not a terminus reaches a firm terminus of its own
subject through that graph, by any path of the three roles. Reachability is
the test, not the presence of an entry: a chain that ends on a scheduled
intention, or on a terminus that is still tentative, is unserved all the way
down, and an instance reaches its terminus through the recurring intention it
is an instance of. A terminus grounds an intention: it is what the intention
is ultimately about, and an intention with none is a duration floating free.
Under `intentions/0.1` an unserved intention is a validation warning that
names the fix, and a write that would leave the intention it writes unserved
is accepted and reports it. From `intentions/0.2` on both are refused.
(Informative: this is the role a particular plays for a DKF claim, which DKF
likewise refuses without one.) The refusal covers only the intention being
written: setting a terminus tentative is accepted, and what rested on it
becomes unserved until it is grounded again.

The walk passes through retired intentions. At a link to one retired as
`superseded`, it continues at `superseded_by`; at a link to one retired any
other way, it continues through that intention's own `serves`. Ending a
recurring arrangement therefore leaves its remaining instances grounded, to be
retired individually. A terminus grounds only while it is firm and unretired:
a retired terminus grounds nothing, and a superseded one grounds through its
successor. A terminus superseded by several grounds through each of them: the
walk tries every successor and grounds if any does, and a walk that comes back
round through `superseded_by` ends there, on each branch alike. A means whose end was abandoned is still served, but validation
warns, naming the end, because a means that has outlived its point is worth
the person's attention. A means whose end was fulfilled raises nothing, since
finishing in another order is routine.

A terminus is the person's word. It is inert until it is `firm`, grounding
nothing and authorising nothing, and
no policy applies to a terminus, so `firm` on one comes only from an act whose
`source` carries no harness. A harness may draft a terminus, tentative, as it
drafts anything; validation reports it as a draft, and every intention that
reaches only drafts is unserved until the person firms one. An invented practice
at the top of the graph is therefore visible, grounds nothing, and waits.

A terminus is structural more than assertive: it is what the graph hangs
from, not a claim that lapses. A practice is never finished, so a
terminus retires only as `abandoned` or `superseded`, and its `superseded_by`
names a terminus of the same subject, or several. Retiring a terminus is refused when it
would leave some intention that is served now with no firm terminus, and the
refusal names those intentions and the two alternatives: set the terminus
tentative to withdraw it, or supersede it with one or more termini, at least
one of them firm, to replace or refine it. An intention with another firm ground does not block, nor do the dependents
of a draft, nor desires, nor intentions firmed under it as a policy. A firm
terminus is retired only by the person's own act; a harness may retire a
tentative terminus only when it wrote it, its `source` carrying a harness.
Supersession is how a reason evolves. What rested on the old terminus rests
on the new one with no edit, and the change shows in `retired.kind`, where a
terminus reworded in place would show nothing.

A person's sense of what they mean to keep doing is refined over time, and one
practice is often found to be two: *looking after my health* becomes *staying
strong into old age* and *keeping a calm mind*. A terminus may therefore be
superseded by a list of termini, and the record says what happened, where
`abandoned` would say the practice was dropped and a single successor would
say half of it. What rested on the old terminus stays grounded through the
split, but nothing yet says which successor each dependent is for, so
validation reports each one at info level with re-pointing as the fix. It is
information and not a warning, because a dependent may truly serve both, and
which practice an intention is for is the person's to say. Once every
dependent is re-pointed the finding goes quiet and the list remains as the
trail. A practice found to serve a deeper one is not layered: the deeper one
supersedes it, and the earlier wording is kept in the retirement `reason` or
in a record outside this format, since a terminus stays a sink. An early, uncertain practice,
taken up to find out whether it is one's own, is an ordinary terminus, refined
in the same way.

Not everything that is never finished is a terminus. A garden is never
finished either, but a person may keep it alive for something else, such as
*appreciating nature*. That is upkeep, and what it is for is the terminus. Two
questions tell them apart: could it ever be done, and what is it for? When a
person says they want to keep something up and has not said why, a harness
should record it as a desire and ask, and should not draft a terminus from it
before they answer. Their answer decides: someone who gardens for its own sake
has named a terminus, and where they cannot say, the desire stands. Other
wants need no such question. Once the person has committed to the upkeep and
its terminus is firm, it is an intention serving the terminus
`for-the-sake-of`, and what is done for it serves it `in-order-to`: water the
plants, in order to keep the garden alive, for the sake of appreciating
nature. Upkeep already filed as a terminus is superseded by what it is for,
as above, and may be written again as an intention. Validation reports none
of this.

**Recurring intentions and occurrences.** An intention with a `cadence` is a
recurring intention. Its window carries a calendar anchor with a start, and
the cadence expands within it. Each granule the rule yields is an
*occurrence*. An occurrence is computed whenever it is read and has no file
and no id: it is identified by its recurring intention and the granule. Its
window has that granule as its calendar anchor and the recurring intention's
clock anchor, it has the recurring intention's subject, title, description,
duration, activity, location and parties, and it is tentative. No read writes
it. The occurrences in view are those whose window ends after now and starts
within `resolver.horizon`, so one that runs past midnight is in view until it
ends. A retired recurring intention has none.

An occurrence becomes an *instance*, an ordinary intention carrying
`instance-of` and `occurrence`, when someone acts on it: placing it, adopting
a commitment for it, retiring it, editing it, firming it, acknowledging a flag
that names it on either side, or referring to it from another object. The
instance is written by that act, with its `source` and `timestamp`, and every
rule governing the act applies. A refused act writes nothing, and nothing else
writes an instance. An act may name any occurrence the rule yields, past or
beyond the horizon, subject to the act's own rules. One naming a day the rule
does not yield is refused, as is one naming an occurrence of a habit or of a
retired recurring intention. An act on an occurrence that already has an
instance applies to the instance.

An instance stands in for its occurrence from then on, retired or not. So
retiring one instance skips one occasion and it stays skipped, and moving
Saturday's shop to Sunday leaves `occurrence` at Saturday and no second shop
on the Saturday. An instance keeps the fields it was written with: editing the
recurring intention reaches every occurrence nobody has acted on, and no
instance. Retiring the recurring intention ends the arrangement and leaves any
instances to be retired individually.

An occurrence nobody acted on lapses when its window has passed. It leaves the
view and nothing is written. The format does not say that it was done, or that
it was missed. Retiring it afterwards as `fulfilled` or `abandoned` is an act
like any other, and writes the instance. Listing a past range computes what
the rule yields as it stands now, which is not a record of what was planned
then.

Under `intentions/0.1` and `intentions/0.2` every instance within the horizon
is instead written to disk, by an explicit `generate` operation that
resolution also runs before it ranks. It is idempotent on
`(recurring, occurrence)`, skips a habit, and creates nothing where an
instance exists, retired or not.

**Habit.** A recurring intention practised long enough becomes habit: its
context cues it, and it no longer needs a plan to happen. `habit: true` says
so. It is admitted only on an intention carrying `cadence`, and only the
person's own act sets it: a write that sets it is refused when its `source`
carries a harness, and no policy authorises it. A harness may suggest it after
a run of fulfilled instances. Clearing it reverts, and anyone may do that,
since it only brings the plan back into view. A habit has no occurrences.
Instances already written are left as they are: an unplaced one is dormant
while its recurring intention is a habit, so resolution refuses it,
`unresolved` omits it, and consistency does not count it, while a placed one
keeps its placement until the person retires it. Reverting wakes the dormant
instances and brings every other occurrence back into view. A habit is not
retired, because nothing has ended. It stays active, and so stays grounded:
when the person sets the terminus it serves tentative, the habit is unserved,
which is how the format notices a habit that has outlived its reason. A habit
reserves no time. One that holds a fixed hour is reflected in the person's
availability, which no longer offers that hour. `habit` is admitted from
`intentions/0.2` on. In a 0.1 workspace a write that sets it is refused,
naming `migrate`, and one that arrives by merge is hashed and treated as
absent.

**Policies.** A policy is a terminus carrying `auto_select` or `auto_firm`,
each a condition with terms `max_duration` and `stability`. A condition is
satisfied when every term it states holds for the intention being acted on.
Conditions are admitted on termini only: an intention with a window, a
duration, or any `serves` entry may not carry them, because a scheduled thing
must not be able to authorise a firming. These are the only means by which a
harness may select a candidate or set `firm` without a person's direct act. A
policy is itself an intention the person holds, so the will that acts is
still theirs. A policy's condition applies only to intentions that are not
termini: no policy firms a terminus or selects for one. And it applies only
while the policy is firm. A tentative policy is a draft: a harness may write
one, and until the person firms it by their own act, firming and selection
refuse to act under it, naming the draft and the act that makes it the
person's. Setting a firm policy tentative suspends it; retiring it ends it.
Either withdraws what rested on it.

**Location.** A place is a URI the person chooses, matched by exact equality:
a room, a house, a city, a meeting link. The format owns no hierarchy of
places and requires no coordinates; what a URI denotes is a fact about the
URI. A `geo:` URI is admitted, and it is to place what a clock bound is to
time. A room that must be booked and is also where the thing happens appears
in both `parties` and `location`: one consumes supply, the other constrains
placement.

**Calendar hold.** When a placement is selected, a harness with write access
to the person's calendar may write a busy hold for it. An intention with
`parties` gets a commitment, and the hold is the commitment's. An intention
with no `parties` gets none, so it carries the link itself: `external`,
`{system, uid}`, the only link between the intention and that event. It is
present only with a `placement`, no two intentions share one, and a write that
adds `parties` to an intention carrying it is refused unless it clears it. A
harness may set or clear it without a policy; it confers nothing.

A hold carries the least that makes it legible to the person in their own
calendar: the placement's start and duration (all-day form for an all-day
placement, and a local time in the placement's zone where `start` carries
one), `placement.location` where it is a URI, and the `title` as
`SUMMARY` or `title`. It is always opaque (`TRANSP:OPAQUE`,
`freeBusyStatus: busy`), since an intention is never transparent, and it
carries `STATUS:TENTATIVE` for a tentative intention and `STATUS:CONFIRMED`
for a firm one (JSCalendar `status: tentative` or `confirmed`). Nothing else
crosses: no description, serves graph, activity, policy or source.

An imported event whose `system` and `uid` match an intention's `external`,
retired or not, is that intention's own hold coming back, and creates no
commitment. That prevents the loop only from then on. A hold imported before
it was recognised (by a harness that wrote holds before the field existed, by
an older importer, or by a merge) leaves an intention and an unretired
commitment linked to one event, which overlap and clash. Validation reports
the pair as a warning, and a write that sets such a link is accepted and
reports it too. If the commitment is the intention's own hold, the fix is to
retire it as `cancelled`, which leaves the intention untouched; if it is a
real event that shares the UID, the fix is to clear the intention's
`external`. A replacing selection keeps `external`, so the harness moves the
same event. Retirement keeps it too: the harness releases the hold of an
intention retired as `abandoned` or `superseded` and leaves the hold of one
retired as `fulfilled`, which needs no write to the workspace.

The hold is never a reply. Answering an invitation changes a party's status
and stays that party's own act. Nor is availability ever written as busy time:
availability is supply, not occupation, and publishing it for others to book
is federation (see [Status](#status)).

**Scheduling projection:** `subject`, `duration`, `window`, `stability`,
`activity`, `location`, `parties`, `serves`, `cadence`, `habit`, `occurrence`,
`placement`, `retired.kind`. Neither `version`, `firmed_under` nor `external`
is in it: a hold mirrors the placement, which is already hashed, so writing or
moving one changes no version. `habit` is in it from `intentions/0.2` on (see
Versioning); the 0.1 projection is the same list without it.

### `AVAILABILITY`

A standing statement that some particular has capacity for a kind of
engagement within a window. Any absolute URI may be a subject: a person, a
room, a vehicle, a shared instrument. The format does not require the subject
to exist in any registry.

```yaml
id: avl_01a06d12-9b7e-7c03-a5d1-6e2f4a8b0c77
version: sha256:2e91…a47b
subject: https://example.com/people/ada
title: Tuesday mornings for deep work
capacity: PT3H
window:
  calendar: 2026-09/2026-12
  clock: 09:00/12:00
activities:
  - deep-work
  - writing
location:
  - https://example.com/places/home
cadence: FREQ=WEEKLY;BYDAY=TU
valid_until: 2026-12
scope: personal
source:
  author: https://example.com/people/ada
timestamp: 2026-09-04T09:20:00Z
```

Fields, in canonical order:

| Field | Required | Meaning |
|---|---|---|
| `id` | yes | |
| `version` | yes | The projection hash. |
| `subject` | yes | URI of the particular whose availability this is. Never defaulted, because supply is often another particular's, a room's or a colleague's, and must not silently become the person's. |
| `title`, `description` | no | Prose. |
| `capacity` | yes | A DURATION: the capacity offered per occasion, optionally ranged. May be shorter than the window's clock interval. |
| `window` | yes | A WINDOW. |
| `activities` | no | Activity terms this supply is good for. Absent means anything. |
| `location` | no | URIs at which this capacity holds. Absent means anywhere. |
| `cadence` | no | An RRULE. Makes this recurring. |
| `valid_until` | no | EDTF expression or datetime. See validity horizon. |
| `scope` | yes | `personal`, `organisation`, or `public`. Only ever widened. |
| `source`, `timestamp` | yes | |
| `retired` | no | At most one RETIREMENT record, kind `retracted` or `superseded`. |

**Conditional is a filter, not a reason.** It constrains which intentions this
supply may serve, by exact match on `activity`. It carries no chain of reasons
and never references the intention graph.

**Location is the second filter.** An availability with `location` supplies an
intention only if the intention has no `location` or the two lists share a
URI. Place rides on the availability that offers the capacity: *Tuesdays at
home for deep work* is one object. Supply for a subject is the union of their
availabilities, and two overlapping capacities at different places are
alternatives, not a contradiction. Whereabouts has the opposite rule: where a
person will be narrows every candidate it covers. That is a different object,
not a different rule for this one, and it is not in this version (see
[Status](#status)). Until it is, a location-free capacity supplies an at-home
intention on a day the person is away, and nothing flags it.

**Capacity is consumed.** Each occasion offers its `capacity` (the `max`
when ranged), less the opaque, unretired placements already resting on it. Two
two-hour intentions cannot both land on one three-hour morning. A commitment
consumes a party's capacity only where that party is `tentative` or
`accepted`. An intention's placement and the commitment created from it count
once against the subject, and that placement consumes whatever the subject's
party entry says. A transparent commitment consumes nothing.

**Scope has a subject.** `personal` availability is supply only for an
intention whose subject, or one of whose parties, is the availability's
subject. `organisation` and `public` availability are visible to any resolver
whose `resolver.scope` is at or narrower than theirs. So in an organisation
workspace Priya's personal Tuesdays are never Ada's supply unless Priya is a
party to what she is placing.

**No instances.** Recurring availability is one object re-evaluated at
resolution time. A standing disposition is not an act and needs no
per-occasion retrieval.

**Validity horizon.** A capacity can silently stop being true with no
triggering event. One-off availability expires with its window. Recurring
availability without an explicit `valid_until` is treated as valid until its
`timestamp` plus the workspace's `availability.default_horizon`; the
recommended default is one quarter, `P13W`. Past the horizon the availability
is unusable as supply, not false: any commitment resting on it carries an
`expired-ground` flag, and reconfirmation is an edit to `valid_until`. The
horizon is checked at resolution and consistency time, never by a background
sweep.

**Renewal versus supersession.** Renewing is an edit to `valid_until` on the
same object. Changing the window, capacity, activities, or location is a different
disposition: a new object, with the old one retired as `superseded` pointing at
it. A tool refuses an edit that changes those terms in place.

**Scheduling projection:** `subject`, `capacity`, `window`, `activities`,
`location`, `cadence`, `valid_until`, `retired.kind`.

### `COMMITMENT`

The interpersonal object, and the point at which this format hands off to an
external calendar. The one other link is a solo intention's calendar hold.
An intention becomes a commitment when it must interlock with another party.

```yaml
id: cmt_01a06d15-3f8a-7d61-8c2b-9a4e6f1d3b05
version: sha256:b60f…3c1d
parties:
  - uri: https://example.com/people/ada
    status: accepted
  - uri: https://example.com/people/priya
    status: tentative
  - uri: https://example.com/rooms/3
    status: accepted
placement:
  start: 2026-09-15T10:00:00+10:00
  duration: PT1H
  location: https://example.com/rooms/3
intention: int_01a06d10-4c2e-7a91-b3f0-2d8e1a7c5b44
origin: resolution
resolution: res_01a06d14-7e2c-7b19-a0d3-5c8f2e4a6b91
external:
  system: jscalendar
  uid: 2a6f0b3e-4d1c-4e8a-9b7f-0c5d3e2a1f44
title: Budget narrative review
source:
  author: https://example.com/people/ada
  harness: claude
timestamp: 2026-09-08T14:02:00Z
acknowledgements: []
```

Fields, in canonical order:

| Field | Required | Meaning |
|---|---|---|
| `id` | yes | |
| `version` | yes | The projection hash. |
| `parties` | yes | `{uri, status}` per party, sorted by `uri`; status `tentative`, `accepted`, or `declined`. A different shape from an intention's `parties`, which are bare URIs. `tentative` here is a party's answer in iCalendar's sense, tentatively accepted, not an intention's stability. |
| `placement` | yes | A PLACEMENT. Commitments always have one. |
| `intention` | no | The intention this fulfils. Set by resolution, or on an import when the person adopts it (see Adopting an imported commitment); an import never sets it. |
| `origin` | yes | `resolution` or `import`. |
| `resolution` | no | The RESOLUTION record's id, present when and only when `origin` is `resolution`. |
| `transparent` | no | `true` means this occupies none of the subject's time. Absent means `false`, and a writer omits it when false. Only an import may set it. |
| `external` | no | `{system: icalendar or jscalendar, uid}`. The commitment's only link to an external calendar. |
| `title`, `description` | no | Prose. |
| `source`, `timestamp` | yes | |
| `acknowledgements` | yes | Append-only list. |
| `retired` | no | At most one RETIREMENT record, kind `cancelled`. |

**Two origins.** A commitment from a resolution is consistent with availability
and intention by construction. A commitment from import is not: external
calendars have no concept of availability and cannot respect it, so an
imported commitment is expected to clash with what the person meant. It is
created exactly as the import states it and the clash is surfaced as a flag.
An import creates one commitment per occurrence brought in, sharing the
external `uid`, and never creates an intention or an availability. Its
`parties` are mapped from the event by rule (below), and it names no
intention: only the person can say an event is an intention's occasion.

**Parties on import.** An import is made on behalf of one subject, the
workspace's `defaults.subject` unless the import names another. Each iCalendar
`ATTENDEE` and the `ORGANIZER`, and each JSCalendar participant with a
calendar address in `sendTo` (`imip` first), becomes one party. An entry that
only receives information (`ROLE=NON-PARTICIPANT`, or JSCalendar `roles`
holding only `informational`) does not, since nothing occupies it, and nor
does an entry with no address. A room or resource does: it is a particular,
as in an intention's `parties`. The party's `uri` is the subject URI under
which `calendar.addresses` lists that address, or else the address itself, a
`mailto:` lowercased in full so that the hash does not depend on case. One
`uri` gives one entry, an attendee entry's status winning over an organizer's.

| `PARTSTAT` / `participationStatus` | `status` |
|---|---|
| `ACCEPTED` | `accepted` |
| `TENTATIVE`, `NEEDS-ACTION`, or absent | `tentative` |
| `DECLINED`, `DELEGATED` | `declined` |

An organizer with no attendee entry is `accepted`: organising is their act. A
delegate listed on the event is their own entry. The subject is always a
party. Where the event names them, their status is mapped as above, so it is
what they did in their own calendar. Where it names no one, as with a ticket
or a block they entered, they are `accepted`, the event being in their
calendar by their own act. Where it names others but not them, they are
`tentative`. Nothing else about an attendee crosses. Every import of an event
applies the same mapping, so two importers agree on `parties` and on the
version; a status changed on re-import is that party's act as it reached the
calendar: another party's reply, or the subject's own answer.

An event that names no one but the subject imports as a commitment directed
at no one. That is still a commitment, received from outside, and validation
reports it at info level as something that may be better recorded as an
intention.

**Adopting an imported commitment.** A person who plans a concert as an
intention and also has the venue's ticket event in their calendar has two
objects for one evening. Adopting says the event is the intention's occasion.
It is a selection, so it is recorded as one: a RESOLUTION record with
`selector: person` and `candidates_considered: 1`, whose placement is the
commitment's and need not be among the candidates; the intention gains that
placement; and the commitment gains `intention`, keeping `origin: import` and
no `resolution`. The event stays the venue's: no hold is written, and a
re-import keeps the link. It is refused unless the intention is unretired, its
subject is one of the commitment's parties, it has no `parties` (one that has
them gets its commitment from resolution), it carries no `external` (the
event is now its calendar presence; clear the hold first), and no other
unretired commitment names it. A harness may perform it on the person's
instruction, never under a policy. If the event later moves, the commitment's
placement and the intention's differ and validation warns, naming both;
adopting again is the fix. Cancelling an adopted commitment clears the
intention's placement, as for any commitment.

**Party status is that party's act.** A status changes only through an explicit
act attributed to the party: the workspace owner's own action for their entry,
an imported iTIP reply for another's. No resolution, consistency check, flag,
or policy changes a status. A commissive status requires sincerity, and
software cannot supply it.

A status also decides whose time this occupies. The commitment occupies a
party's time, consuming their capacity and standing to be displaced by their
resolutions, exactly where that party's own entry is `tentative` or
`accepted`. A party at `declined` is not occupied by it, and one party's
decline changes nothing for the others, whose commitment still stands. A
calendar that kept charging someone for a claim they refused would be the
imposition this format exists to surface. Where the commitment fulfils an
intention, that intention's placement occupies its subject's time on its own,
so a decline by the subject frees nothing while the placement stands: the
two disagree, and the disagreement is a `party-declined` flag.

**Cancellation** appends a RETIREMENT record of kind `cancelled`. It does not
retire the intention; the intention's placement is cleared so it may be
resolved again.

**External reference only.** Recurrence, timezone definitions, alarms, attendee
delegation, and iTIP negotiation stay in the external system. Nothing of them
is copied here. Of attendee metadata, only each participant's calendar
address and participation status cross, as `parties` (see Parties on import). The one exception is place: a JSCalendar `locations` or
`virtualLocations` entry with a URI, or an iCalendar `LOCATION` that is a URI,
becomes `placement.location` on import and is written back on export.
Free-text locations are dropped. Two more properties cross: iCalendar
`TRANSP:TRANSPARENT` or JSCalendar `freeBusyStatus: free` becomes
`transparent: true` and is written back on export, an absent `TRANSP` being
opaque; and a `DTSTART` of value type `DATE`, or JSCalendar `showWithoutTime`,
becomes an all-day placement and is written back in that form. And a start's
zone crosses by name. An iCalendar `DTSTART;TZID=` or a JSCalendar `timeZone`
that is an IANA name becomes the zone suffix on `placement.start`, with the
offset the event gives at that instant. A UTC start, or a `TZID` that is not
an IANA name (a Windows zone, a custom `VTIMEZONE`), imports as an offset
alone, since mapping it would assert a zone the event never named. On export
a zoned start is written as a local time in its zone, `DTSTART;TZID=` or
`start` with `timeZone`, and the exporter supplies whatever zone definition
the external format needs. The name refers to the IANA database, as a
location URI refers to a place; no zone definition is ever stored. An event that
is an intention's own hold is recognised by its `uid` and not imported (see
Calendar hold under INTENTION).

**Transparency.** A commitment from a resolution consumed supply to exist and
is opaque by construction; `transparent: true` on it is a validation error.
Transparency arrives only from outside, as a conference week or a colleague's
leave that shares the calendar without claiming the person's time. Where the
subject will be, as their own statement, is presence (see [Status](#status)),
not a transparent intention.

**Scheduling projection:** `parties`, `placement`, `intention`, `origin`,
`resolution`, `transparent`, `external`, `retired.kind`.

### Records

Objects are edited in place. What happens to them is recorded, never edited.
One record type stands alone because it relates several objects and recurs;
two are embedded because each is about exactly the object it sits in.

#### `RESOLUTION`

The act of selecting one candidate placement for an intention. Resolution the
operation produces a ranked candidate set; the record is written only when
someone chooses.

```yaml
# resolutions/2026-09/res_01a06d14-7e2c-7b19-a0d3-5c8f2e4a6b91.yaml
id: res_01a06d14-7e2c-7b19-a0d3-5c8f2e4a6b91
version: sha256:e4a2…917c
intention: int_01a06d10-4c2e-7a91-b3f0-2d8e1a7c5b44
placement:
  start: 2026-09-15T10:00:00+10:00
  duration: PT1H
selector: person
candidates_considered: 4
displaced:
  - int_01a06c88-2b5d-7f40-9e17-3a6c8d0b2e59
supply:
  - avl_01a06d12-9b7e-7c03-a5d1-6e2f4a8b0c77
presumed:
  - mailto:someone@another-company.example
source:
  author: https://example.com/people/ada
timestamp: 2026-09-08T14:02:00Z
```

`selector` is `person` or the id of the firm policy whose `auto_select`
condition authorised automatic selection. `selector` says whose will chose;
`source` says which hand performed it. A harness selecting under a policy
carries the policy in `selector` and itself in `source.harness`. A record is
history: if the policy it names is later set tentative or retired, validation
warns that the act was authorised under a policy since withdrawn, and the
placement stands, the person's to keep or re-resolve. `supply`
names the availabilities the placement was chosen against: what the selector
saw, kept outside the projection. It is not what the placement rests on now,
which consistency recomputes from the current workspace. `presumed` names the
parties that contributed no supply because the workspace does not track them,
so a reader sees whose time the placement assumes without evidence. Both are
provenance and neither is in the projection.

On selection the intention gains the placement. If the intention has
`parties`, a COMMITMENT is created with every party, the subject included, at
`tentative`. Anything the placement displaces is listed and flagged; it is not
retired, moved, or changed.

Selecting for an intention that already has a placement is refused unless the
caller asks to replace. Replacing clears the old placement, writes the new one,
and adds a new record; the old record stays. A live commitment resting on the
old placement is cancelled, with the new resolution's id as the reason, and a
fresh one is created with every party tentative, because a placement its
parties accepted cannot move under them.

**Scheduling projection:** `intention`, `placement`, `selector`, `displaced`.

#### `ACKNOWLEDGEMENT`

An entry in the `acknowledgements` list of an intention or commitment, saying
that the person has seen a specific flag against a specific state of a
specific counterpart and is proceeding anyway.

```yaml
acknowledgements:
  - kind: window-clash
    counterpart: int_01a06c88-2b5d-7f40-9e17-3a6c8d0b2e59
    counterpart_version: sha256:9f2c…e41a
    reason: The review matters more than the reading block this week.
    source:
      author: https://example.com/people/ada
    timestamp: 2026-09-08T14:05:00Z
```

The list is append-only and may be appended to even after the object is
retired. A flag is suppressed while an acknowledgement matches its kind,
counterpart, and the counterpart's current version; when the counterpart's
projection changes the acknowledgement lapses, the flag returns, and the old
entry stays. The person acknowledged a state of affairs, not any future one.
Acknowledgements are excluded from the projection.

An acknowledgement carries everything a later record needs to say what was
decided and why, citing the object by id and version. This format does not
write that record and does not say what format it takes; a DKF claim is one.

#### `RETIREMENT`

A single `retired` block appended to an object. Active is the absence of the
block; there is no status field.

```yaml
retired:
  kind: superseded
  reason: Split into two shorter sessions after the scope changed.
  superseded_by: int_01a06d20-5a3b-7e88-b1c4-7d9e0f2a4c66
  source:
    author: https://example.com/people/ada
  timestamp: 2026-09-10T08:30:00Z
```

Kinds are per type:

| Object | Kinds |
|---|---|
| desire | `abandoned`, `superseded`, `adopted` |
| intention | `fulfilled`, `abandoned`, `superseded`; a terminus only `abandoned`, `superseded` |
| availability | `retracted`, `superseded` |
| commitment | `cancelled` |

`superseded_by` is required when and only when `kind` is `superseded`, and
validation requires its target to exist; on a terminus, it must be a terminus
of the same subject. A terminus refined into several carries a list of two or
more distinct termini of its subject, sorted by id, as a block sequence:

```yaml
retired:
  kind: superseded
  reason: Looking after my health turned out to be two things.
  superseded_by:
    - int_01a07b10-1c2d-7e3f-8a4b-5c6d7e8f9a01
    - int_01a07b10-1c2d-7e3f-8a4b-5c6d7e8f9a02
  source:
    author: https://example.com/people/ada
  timestamp: 2026-11-12T08:00:00Z
```

A single successor is always written as an id, never as a one-element list,
and no other object carries a list there. `adopted_as`, on a desire, is
required when and only when `kind` is `adopted`, and validation requires its
target to exist and be an intention. A retired object is never edited
again except to append acknowledgements, and its file is never deleted.
`retired.kind` is part of the projection, because a retired object no longer
clashes with anything and consistency must see that; `reason`, `source`, and
`timestamp` are not.

### Values

#### `DURATION`

An ISO 8601 duration, optionally ranged:

```yaml
duration: PT90M
# or
duration: {nominal: PT1H, min: PT30M, max: PT2H}
```

When ranged, the nominal value lies within the range and resolution prefers it.
A zero duration is written `P0D`, on disk and in the projection.

#### `WINDOW`

The bounds within which an intention should happen or an availability holds,
stored as the person expressed it. A window never stores computed start and
end datetimes. Its bounds are computed when a resolver needs them, from the
resolver context (`resolver.timezone`, and `resolver.hemisphere` for neutral
season codes) in `intentions.yaml` or overridden on the call. Week granules
are ISO weeks, Monday to Sunday, in every context.

A window has one or more of three anchors, and a placement must satisfy
every anchor present:

```yaml
window:
  calendar: 2026-W37                       # a calendar anchor: EDTF
  relative:                                # a relational anchor: RFC 9253
    target: int_01a06cf2-8e11-7b3a-9c7d-4f0a2b6e8d13
    relation: FINISHTOSTART
    gap: {min: P0D, max: P3D}
  clock: 09:00/12:00                       # a clock anchor: time of day
```

**Calendar anchor.** An ISO 8601-2 / EDTF expression from the admitted subset:

| Expression | Means |
|---|---|
| `2026`, `2026-09`, `2026-W36`, `2026-09-04` | that year, month, week, day |
| `2026-21` … `2026-24` | spring, summer, autumn, winter, resolved by `resolver.hemisphere` |
| `2026-25` … `2026-28` | Northern spring, summer, autumn, winter (EDTF) |
| `2026-29` … `2026-32` | Southern spring, summer, autumn, winter (EDTF) |
| `2026-33` … `2026-36` | Q1 … Q4 (EDTF quarter codes) |
| `2026-W36/2026-W38` | a bounded interval between granules |
| `../2026-09` | by the end of September |
| `2026-09/..` | from September on |

Northern spring, summer, autumn and winter are March to May, June to August,
September to November, and December to February; Southern are September to
November, December to February, March to May, and June to August. A season
that begins in December starts in the granule's year and runs into the next.
`resolver.hemisphere` defaults to `north`, which is what every EDTF reader
assumes; a Melbourne workspace sets `south` once rather than writing `29`
every time. EDTF uncertain and approximate qualifiers (`?`, `~`, `%`) are not
admitted; a qualifier with no resolution semantics is decoration.

Deixis is resolved at write time; bounds are resolved at resolution time. A
person who says *this week* on 2026-09-04 gets `2026-W36` in the file, so the
object means the same week a month later. What `2026-W36` starts and ends at in
clock time depends on the resolver's timezone, and is never written. A writer
that accepts deictic terms recognises at least `today`, `tomorrow`,
`this-week`, `next-week`, `this-month`, `next-month`, `this-quarter`,
`next-quarter`, and `this-year`, each the granule containing the current
instant in the resolver's timezone or the one after it. Because weeks are ISO
weeks, `this-week` on a Sunday is the week ending that day; a writer talking
to someone whose week starts on Sunday may ask which week was meant, since
the format carries no such preference.

**Relational anchor.** `target` is another intention or commitment; `relation`
is one of `FINISHTOSTART`, `FINISHTOFINISH`, `STARTTOFINISH`, `STARTTOSTART`
as defined in [RFC 9253](https://www.rfc-editor.org/rfc/rfc9253); `gap` is an
optional `{min, max}` pair of ISO 8601 durations, generalising RFC 9253's
single `GAP` into a range so that *within three days after X* is expressible.
The dependent window holds the reference, inverting RFC 9253's convention of
placing the relation on the predecessor, to match the outbound-reference rule.
Each relation bounds one end of the candidate by one end of the target;
`min` defaults to `P0D` and an absent `max` is unbounded above:

| Relation | Constrains |
|---|---|
| `FINISHTOSTART` | candidate start in `[target end + min, target end + max]` |
| `STARTTOSTART` | candidate start in `[target start + min, target start + max]` |
| `FINISHTOFINISH` | candidate end in `[target end + min, target end + max]` |
| `STARTTOFINISH` | candidate end in `[target start + min, target start + max]` |

A relational anchor whose target has no placement, or is retired or
cancelled, is a constraint between two unresolved windows, not an error;
resolution reports the dependent intention as blocked on its target.

**Clock anchor.** An ISO 8601 time-of-day interval, `HH:MM/HH:MM`, read in
the resolver's timezone and applied to every local day the other anchors
admit. The start is inclusive and the end exclusive. The interval may cross
midnight, in which case it belongs to the local day of its start. Absent
means whole days. Like the other anchors it is stored as written and its
bounds are computed when needed, so *mornings* survives a move between
zones; where a clock time does not exist on a given day, the resolver follows
[RFC 5545 §3.3.5](https://www.rfc-editor.org/rfc/rfc5545#section-3.3.5) for
nonexistent local times. Time of day lives here and nowhere else.

Temporal relations live here and nowhere else. `DEPENDS-ON`, `FIRST`, `NEXT`,
`PARENT`, and `CHILD` are not admitted anywhere: the first three are precedence
without scheduling semantics, which `FINISHTOSTART` already expresses; the last
two imply a tree, and the intention graph is not one.

#### Cadence

Where an object carries `cadence`, it is an iCalendar RRULE
([RFC 5545 §3.3.10](https://www.rfc-editor.org/rfc/rfc5545#section-3.3.10)).
using only its date-level parts: `BYHOUR`, `BYMINUTE`, and `BYSECOND` are not
admitted, because time of day belongs to the window's clock anchor. An object
carrying `cadence` has a window with a calendar anchor, and the rule expands
from a seed: the first local day of that anchor's lower bound, or, when the
bound is open (`../X`), the first day of the horizon the caller supplies.
Under `intentions/0.3` an intention carrying `cadence` may not have an open
lower bound, because its occurrences would then depend on when they were
computed; an availability still may.
`WKST` defaults to `MO` unless the rule says otherwise. Cadence expresses only
a repeating pattern. `RDATE`, `EXDATE`, and `RECURRENCE-ID`
are never used: a skipped occurrence is a retired instance.

#### `PLACEMENT`

A concrete start, a duration, and optionally one location:

```yaml
placement:
  start: 2026-09-15T10:00:00+10:00[Australia/Melbourne]
  duration: PT1H
  location: https://example.com/rooms/3
```

`start` is an RFC 3339 datetime with offset, or a calendar day. A calendar
day makes the placement all-day: `duration` is then whole days and the
placement spans those local days in the resolver's timezone, so a day with a
timezone transition is still one day. Resolution writes datetimes; only an
import writes a calendar day.

**Zone.** A datetime `start` may carry an
[RFC 9557](https://www.rfc-editor.org/rfc/rfc9557) suffix naming the IANA time
zone whose clock the placement was made on. An offset fixes an instant but not
a place: `+10:00` is Melbourne in winter and Brisbane all year, and only the
zone says which local time was meant once the resolver's timezone or a
government's daylight-saving rules change. The suffix is a bare zone name.
An offset-form suffix (`[+10:00]`), any other suffix tag, and the critical
flag `!` are not admitted, nor is a suffix on a calendar day or on any
datetime but a placement's `start` (on an intention, a commitment, or a
resolution record). Resolution writes the zone it resolved in, which is
`resolver.timezone` or the call's override. Import writes the zone the event
names, where that is an IANA name (see External reference only under
COMMITMENT). Adopting copies the commitment's. Nothing adds a zone to a
placement it did not make, so a placement written without one stays as it
is, and valid.

The offset fixes the instant. A placement is what was selected, against the
supply and displacement of that instant, and what its parties answered for. A
rule change that gives the zone a different offset at that instant therefore
moves nothing: the placement stays where its offset puts it, and validation
warns, naming both offsets and re-selection as the way back to the local time
it was made at. The zone changes no computation either. Windows, clock
anchors and all-day spans are still read in the resolver context, and two
placements are compared by instant, duration and location, never by zone.

It exists only on a resolved intention and on a commitment, and is written only
by a resolution or an import. It is the single point where this format touches
clock time and fixed place, and it arrives last. When the intention or its
supply constrained location, resolution picks one URI from the intersection.

---
## Object Model

```
DESIRE         what a person wants and has not committed to — the inbox
                 ← subject: whose it is
                 ← serves[]: for-the-sake-of → a terminus, possibly a draft
                 → retired.kind: adopted, adopted_as → the INTENTION it became

INTENTION      what a person means to do — no other party
                 ← subject: whose it is
                 ← duration, window: how long, within what bounds
                 ← serves[]: in-order-to → other intentions
                             for-the-sake-of → a terminus
                             instance-of → the recurring intention it is an occurrence of
                 ← cadence: makes it recurring; occurrences are computed from it
                 ← habit: held as habit; no occurrences, the reason stays live
                 → placement: written by RESOLUTION
                 ← external.uid: its calendar hold, when it has no parties

AVAILABILITY   what a particular has capacity for — supply
                 ← subject: any URI
                 ← capacity, window, activities[], location[], cadence
                 ← valid_until: after which it is unusable, not false

COMMITMENT     an intention that interlocks with others — the hand-off
                 ← parties[{uri, status}]: status is that party's act alone
                 ← placement: always
                 ← origin: resolution | import; resolution: the record, when so
                 ← external.uid: its link to iCalendar / JSCalendar

records        RESOLUTION      standalone — relates intention, placement, displaced
               ACKNOWLEDGEMENT embedded — "I have seen this flag against this version"
               RETIREMENT      embedded — kind, reason, superseded_by, adopted_as
```

### The serves graph

```
   int: 90 min on the budget narrative
         │ in-order-to
         ▼
   int: board pack out by 2026-W38            int: weekly 1:1 with Priya (recurring)
         │ in-order-to                              │ occurs
         ▼                                          ▼
   int: run the finance function well      int: 1:1, occurrence 2026-09-15
         │ for-the-sake-of                          │ instance-of (back to recurring)
         ▼                                          │ for-the-sake-of
   int: following through  ◀────────────────────────┘
         (terminus: no window, no duration, no serves;
          reference → a record of what Ada holds
          about what she keeps doing, such as
          a DKF claim; never resolved)
```

The graph is a DAG reconstructed by walking outbound references; no object
stores inbound links. A write that would close a cycle is refused, and
validation detects cycles that arrive by merge, reporting each strongly
connected component as an error. Intentions in a cycle are quarantined
(unresolvable, flagged `cycle`); the rest of the graph is unaffected. Termini
are sinks by definition, which removes the most likely accidental cycle.

### The resolution lifecycle

```
  INTENTION (duration + window, no placement)
       │
       │  or an occurrence computed from a recurring intention, with no file
       ▼
  RESOLUTION operation — a function of workspace, intentions.yaml, now
       │  range:  [max(window start, now), min(window end, now + horizon)]
       │  demand: duration, window, activity, subject + parties
       │  supply: ∩ eligible AVAILABILITY per tracked particular
       │          (unretired, unexpired, activities ∋ activity,
       │           location ∩ location ≠ ∅ or either absent, visible,
       │           remaining capacity ≥ duration)
       │          an untracked party constrains no supply and still
       │          brings every placement that occupies them
       │          candidates lie within every clock interval present,
       │          start on a resolver.step grid aligned to each supply
       │          interval, and span the nominal duration (shorter, down
       │          to min, only when the nominal yields nothing)
       ▼
  ranked candidates
       │  1. displaces nothing firm or accepted
       │     (a commitment's status here is the subject's own entry;
       │      overlapping one they declined, or a transparent one,
       │      is not displacement)
       │  2. displaces only tentative
       │  3. requires retiring something firm
       │  then: declared preference; then earliest
       ▼
  selection — a recorded act (person, or a policy the person holds)
       │
       ├──▶ for an occurrence: the instance written first
       ├──▶ intention.placement written (replacing cancels a live commitment)
       ├──▶ RESOLUTION record written (selector, displaced, supply, presumed)
       └──▶ if parties: COMMITMENT created, everyone tentative
```

Resolution refuses an intention that lacks duration or window, is retired,
carries a `cycle` flag, has a relational anchor whose target is unplaced, is
a dormant instance of a habit, or is already placed and the caller did not
ask to replace. A window that has
passed, or starts beyond the horizon, yields no candidates and a reason;
nothing before now is ever offered. It accepts an occurrence on the same terms
as an unplaced instance and writes nothing for it, and refuses one the rule
does not yield or whose recurring intention is retired or a habit. Selecting
for an occurrence writes the instance, its placement, the record and any
commitment as one act.

**A party the workspace does not track.** A workspace holds the capacity of
the people it is for, and mostly cannot hold anyone else's. It tracks a party
exactly when it holds at least one availability whose subject is that party,
retired or expired included. A party it does not track contributes no supply
constraint: resolution places against the subject's own supply and every
tracked party's, and the commitment carries that party `tentative`, which is
already what this format calls someone who has not yet agreed and is the state
an invitation is sent from. A party it does track, whose eligible availability
does not fit, still yields no candidates and is named, because that is the
party's own answer rather than a gap in the workspace. The subject is never
unconstrained by this rule, whatever their records and even where they appear
in their own `parties`.

Untracked means unconstrained, not satisfied. The format presumes nothing
about that party's capacity and records the presumption in `presumed` on the
resolution. And what the workspace does know about them still counts: every
unretired placement that occupies them constrains candidates exactly as a
tracked party's would, so a second meeting with the same person at the same
hour is displacement rather than nothing. A workspace never writes an
availability for a party in order to make a resolution succeed. An
availability is an assertion about that particular's capacity, and inventing
one records a fact nobody asserted about time that is not the writer's to
declare.

One consequence is worth naming, because it looks like a defect and is not:
declaring your first availability makes you strictly harder to schedule with
than declaring none. Supply is a positive assertion, so this is the difference
between having spoken and not having spoken.

Displaced objects are listed and flagged,
never changed.

Which intentions still await a placement, and why, is a listing rather than
an operation on any object: a dry resolution of every unplaced intention, and
every occurrence in view, that could take one, reporting whether it is ready, blocked on a relational target,
without candidates, incomplete, or unresolvable. The reference tool set names
it `unresolved`. It is the inventory of what the person is still carrying
without a plan, and a session that shrinks it has done the format's work. An
intention that only holds others together, such as keeping the garden alive,
is not on it: it has neither duration nor window, and the plan is in what
serves it.

### Composition by reference

*This section is informative. It describes how other formats can use objects
here and places no requirement on an intentions implementation.*

```
  iCalendar / JSCalendar  ◀── external.uid ──  COMMITMENT
                          ◀── external.uid ──  INTENTION (hold, no parties)
                                                    ▲
  this format owns all prospective state            │ id (+ version)
                                                    │
  DKF claim  ── cites ──▶  any object here          │
  (what is believed: contested, evidential)  ───────┘
       └── cites ──▶ EPISODE (what happened: episodes)
  INTENTION.reference ── informal ──▶ any record (never validated)
  An EPISODE names nothing here, and nothing here names an episode.
```

Three deliberate reuses cross the iCalendar boundary: ISO 8601 durations,
RRULE cadence, and the RFC 9253 relation vocabulary. Nothing else does. No
object here depends on a DKF object or an episode to exist or validate, and
no file here changes when either is written.

Where a person keeps all three, the relationship is a loop. A terminus may
reference a claim the person holds about what they keep doing; what was
actually done is recorded as episodes; and DKF claims citing those episodes,
and the intentions they bear on, are the evidence that makes the claim held
rather than aspirational. The link between an episode and an intention is
that claim, not a field in either. A person sees what they keep choosing from what they did,
and the three formats hold the three parts: what was meant, what happened, and
what the person takes it to show.

Retiring an intention as `fulfilled` is the person's act of letting it go,
recorded with when they did so, not when the thing was done. It is not the
evidence that it was done: that is an episode, and whether what happened
fulfilled what was meant is a claim. The two need not agree.

---

## Consistency

The consistency check surfaces every way the prospective graph fails to hang
together. It never decides. Its outputs are flags; what persists is the
person's acknowledgement.

### Flags

A flag has exactly one `kind`, no numeric severity, and is recomputed on every
check rather than stored:

| Kind | Meaning |
|---|---|
| `window-clash` | two placements overlap while sharing a party whom both occupy, or a placement falls where there is no eligible supply |
| `condition-mismatch` | the supplying availability's `activities` does not include the intention's `activity` |
| `location-mismatch` | the placement's location is outside the supplying availability's `location` list, or outside the intention's |
| `expired-ground` | an availability the placement rests on has expired or been retired |
| `intention-inconsistency` | two active unplaced intentions of one subject, neither a dormant instance of a habit, each have candidates alone but no non-overlapping pair; checked pairwise, never globally |
| `party-declined` | a commitment has a party at `declined` while the intention it fulfils is still placed |
| `cycle` | the intention is in a strongly connected component of the serves graph |

A transparent commitment occupies no time and rests on no supply, so it is
never the subject or counterpart of `window-clash`, and never the subject of
`condition-mismatch`, `location-mismatch`, or `expired-ground`: there is no
supplying availability to compare it against. An opaque import still clashes
with everything it overlaps, which is the point.

A commitment and the intention it fulfils are one occupation. They are never
a `window-clash` with each other, whether the commitment came from a
resolution or was adopted, and where both occupy the subject over the same
interval it consumes their capacity once and counts once in resolution. Each
is still checked against everything else.

A decline is flagged only where it contradicts something. An imported
commitment nobody has adopted has no intention behind it, so declining one
frees the decliner's hour and there is nothing left to disagree with. A
commitment from a resolution, or an adopted one, is different: the intention's own placement still occupies the
subject's time, so their decline frees nothing and they have said they will
not attend a thing they still intend at that hour. `party-declined` names
that, on both objects, with the declining party in the detail. A counterparty's
decline is flagged for the same reason, since the arrangement has lost someone
it needed. The person then cancels, replaces, or acknowledges and goes ahead
without them; nothing here decides for them.

What a placement rests on is recomputed at every check: every occasion of
each involved particular that contains it. Nothing stored on the placement or
the resolution record decides this. No containing occasion is a `window-clash`
without counterpart; containing occasions that all fail are reported by why
they fail, as `expired-ground`, `condition-mismatch`, or `location-mismatch`.

Kinds are not graded. `location-mismatch` sits beside `condition-mismatch`
because it has the same shape: the capacity exists but was not offered for
this. Whether two URIs denote compatible places (a meeting link taken from
home) is a fact about the URIs the format does not know, so a mismatch is
never an impossibility judgement. An imported meeting at a place the person
will not be is a different fact, expressible only once presence is modelled,
and would be its own kind.

An occurrence in view is checked wherever an unplaced intention is. A flag
identifies it by its recurring intention and `occurrence` in place of an id,
and its version is the hash it would have if written unchanged. Acknowledging
a flag that names an occurrence, on either side, writes the instance in the
same act, so that the acknowledgement names an id. Writing it unchanged lapses
nothing.

A flag carries `kind`, `subject` (the object it is reported on),
`counterpart` (the other object, where there is one), `counterpart_version`
(the counterpart's projection hash at check time), and a human-readable
`detail`. A clash between two objects is reported on both.

The check runs on creation or projection change of a commitment, projection
change of an availability or intention, every resolution, and on demand. It
never retires an object or changes stability, placement, or party status.

### Acknowledgement, suppression, lapse

A computed flag is suppressed when its subject carries an acknowledgement with
the same kind, the same counterpart, and a `counterpart_version` equal to the
counterpart's current projection hash. If the counterpart's projection has
changed since, the acknowledgement has lapsed: the flag is reported again and
the old entry remains. A prose edit to the counterpart does not lapse it,
because prose is not in the projection.

An imported commitment clashing with declared availability is the technical
signature of someone else's claim on a schedule arriving without the person's
resolve having had any say. Flag-not-decide is how the format makes that
visible and contestable rather than silently absorbed.

---
## Versioning

Every object has a version: the hash of a canonical serialisation of its
**scheduling projection**, the fields that bear on consistency, as listed for
each type above. The version is derived, never declared. It tells states of
one object apart, not objects: two objects with equal projections have equal
versions, as every firm terminus of one subject does, so a version is only
ever compared together with the id it was read from, as an acknowledgement's
`counterpart_version` is with its `counterpart`.

The projection is expressed as a JSON object with values normalised first,
serialised with the JSON Canonicalization Scheme
([RFC 8785](https://www.rfc-editor.org/rfc/rfc8785)), and hashed with the
algorithm named by `hash` in `intentions.yaml`. Normalisation is:

- EDTF expressions in shortest admitted form.
- ISO 8601 durations with zero components dropped; weeks folded into days
  (`P1W` becomes `P7D`); the time part re-expressed from its total seconds as
  hours, minutes and seconds (`PT90M` becomes `PT1H30M`, `PT60M` becomes
  `PT1H`); no conversion between the date part and the time part, so `P1D`
  and `PT24H` stay distinct; no conversion of months or years; zero as `P0D`.
- Datetimes as RFC 3339 UTC with seconds, any RFC 9557 zone suffix dropped,
  so adding, changing or removing a placement's zone moves no version.
- Every set-valued list sorted: references by id then role, commitment
  `parties` by `uri`, and string lists (`location`, `activities`, an
  intention's `parties`, `displaced`) lexically.
- Absent optional fields omitted, and a boolean equal to its documented
  default omitted, so an explicit `transparent: false` hashes as absent.

The version is written `sha256:<lowercase hex>`. This version of the format
admits only `sha256`.

Prose, `source`, `timestamp`, acknowledgements, an intention's `external`,
and a retirement's `reason`, `source`, and `timestamp` are never in a
projection. Editing them leaves the
version unchanged, so an acknowledgement lapses only when what was
acknowledged changed. Every object and every RESOLUTION record carries its
version in the file, immediately after `id`, so that a diff shows whether an
edit touched the projection; the computed value is authoritative and
validation warns when the written value disagrees or is missing.

Projection field sets are frozen per format version, from the moment any
implementation writes the version string into a file, not from any
declaration. `window.clock` and `transparent` joined the 0.1 projection
before any file carried the string. `intentions/0.2` and `intentions/0.3`
hash exactly the fields this document enumerates: 0.3 changes no projection,
so no version moves between them and hashes written under either compare. A
change to any projection is a new
format version, with one named exception. `habit` joined the 0.2 projection
after files carried `intentions/0.2`. It was admitted because it is optional
and omitted at its default, so no existing hash moved. The cost falls on
readers older than the field: they compute a different version for any
object carrying `habit: true`, and they keep generating its instances. No
other field joins a frozen projection this way, including another field
omitted at its default; every further change is a new format version. A
stored `counterpart_version` therefore stays comparable between readers that
know the same format version and agree on its admitted fields, and between
0.2 and 0.3.

A rule this text states as holding under `intentions/0.2` holds under
`intentions/0.3` unless it says otherwise.

### Migration

**From 0.1 to 0.2.** A workspace moves from `intentions/0.1` to
`intentions/0.2` only by an explicit `migrate` operation, the person's act. A
0.2 reader accepts a 0.1 workspace as it is, reading and writing it under the
0.1 rules and shapes until then, and refuses a workspace whose `format` names
a version it does not implement, naming both. The 0.1 rules apply only where
0.2 changed a projection or a refusal; every other rule of this text applies
to a 0.1 workspace the moment a 0.2 implementation writes it. Migration
rewrites each commitment's `origin` from the 0.1 union shape to `origin:
resolution` with a sibling `resolution`, or `origin: import`; renames
`duration` to `capacity` and `conditional` to `activities` on every
availability; recomputes every version under 0.2; rewrites
`counterpart_version` on every acknowledgement whose counterpart's version
changed only because of the migration, so that no acknowledgement lapses for a
change in shape; regenerates the index; and rewrites `format`. Nothing else
changes: no id, no field a person wrote, no `source`, no `timestamp`, no
`retired` record. Migration refuses to rewrite `format` while any intention is
unserved under the 0.2 rule, naming them, so the walk up to termini happens
before the refusal applies.

**From 0.2 to 0.3.** This too is only by `migrate`, the person's act. Until
then a 0.3 reader applies the 0.2 rules for file layout, for generating
instances and for the cadence seed. A 0.1 workspace meets the conditions above
first, and an implementation may do both in one act. Migration moves each
object's file to the path its id derives (see [File Layout](#file-layout))
with its content unchanged, rewrites `format` and regenerates the index, and
by default changes nothing else. It is refused, writing nothing, while any
unretired recurring intention has a window open at the start, where the fix is
a start date, while any id yields no month, or while a target path holds a
file with different content, naming each.

Merge or close open branches first. A branch cut before migration adds files
at the old paths when it is merged later. Running `migrate` again on the 0.3
workspace moves them and regenerates the index, and does nothing where no file
is misplaced.

A 0.2 workspace may hold many instances that say nothing beyond their rule.
When the person asks for it, and only then, migration also deletes them. An
instance qualifies when it is unretired, has no `placement`, `external` or
acknowledgement, no other object refers to it, its unretired recurring
intention still yields its `occurrence`, and every field other than `id`,
`version`, `source` and `timestamp` equals the occurrence's. Migration lists
them before deleting, deletes before it moves files, says when the workspace
is not under version control, and reports how many instances it kept. No other
operation deletes an object's file.

---

## File Layout

```
/intentions.yaml               workspace marker and configuration
/intentions.md                 optional conventions for agents and people
/.intentions                   optional pointer, when tools start elsewhere

/desires/
  2026-09/
    des_01a06d0e-2b1c-7f4a-9e6d-3c5a7b9d1e2f.yaml

/intentions/
  2026-09/
    int_01a06d10-4c2e-7a91-b3f0-2d8e1a7c5b44.yaml

/availability/
  2026-09/
    avl_01a06d12-9b7e-7c03-a5d1-6e2f4a8b0c77.yaml

/commitments/
  2026-09/
    cmt_01a06d15-3f8a-7d61-8c2b-9a4e6f1d3b05.yaml

/resolutions/
  2026-09/
    res_01a06d14-7e2c-7b19-a0d3-5c8f2e4a6b91.yaml

/index.yaml                    derived cache — see below
```

One object per file, in a directory named for its type and, within it, for the
month its id was minted in: the calendar month, in UTC, of the instant in the
first 48 bits of the id's UUIDv7. The rule is the same for every type, and a
path comes from the id and nothing else. An edit never moves a file, and a
change of `resolver.timezone` moves none. It also means that an intention
written on the morning of 1 January in Melbourne is filed under December.

No month is ever closed. An object minted in September may be edited or
retired in January, and a late merge may add a file to an old month. (DKF,
which files its objects the same way, seals old months and indexes each
separately. It can because its objects hardly change once written.)

That is the `intentions/0.3` layout. Under `intentions/0.1` and
`intentions/0.2` the same files sit directly in their type directory. A reader
chooses the layout by the declared `format`, never by looking at the
directories.

A file under a type directory but not at the path its id derives, usually left
by a branch cut before migration, is an error that `migrate` fixes. Readers
still read it: ignoring a placement would offer its hour to something else.
Where one id has files at two paths, validation names both, and readers use
the one at the derived path, or refuse to read the workspace where neither is.

Objects are mutable files edited in place: a window narrowing from `2026-09`
to a concrete placement is the same intention becoming definite, not a new
one. History is git's. Retirement appends, and nothing is deleted, with one
exception: instances that say nothing beyond their rule, on request, when
migrating to 0.3 (see Migration).

### `intentions.yaml`

```yaml
format: intentions/0.3
hash: sha256
resolver:
  timezone: Australia/Melbourne
  horizon: P4W                                # planning horizon: resolution and occurrences
  hemisphere: south                           # optional; north when absent
  step: PT15M                                 # optional; candidate grid
  scope: personal                             # optional; visibility ceiling
availability:
  default_horizon: P13W
defaults:
  subject: https://example.com/people/ada     # optional
  source:
    author: https://example.com/people/ada
calendar:                                     # optional
  addresses:
    https://example.com/people/ada:
      - mailto:ada@example.com
```

`resolver.horizon` is the one planning horizon: how far ahead resolution
offers candidates and how far ahead occurrences are in view. `resolver.step`
is the grid candidate starts lie on, aligned to each supply interval's start.
`resolver.scope` is a ceiling on what shared availability a resolver may see.
`resolver.hemisphere` resolves the neutral EDTF season codes and nothing
else. There is no week-start setting, and no separate horizon for occurrences:
weeks are ISO weeks, and a reader that finds `resolver.week_start` or
`generation.horizon` in an older file ignores it and reports it at info
level. `defaults.subject` is optional. When present it is applied to any
intention written without one; when absent every intention names its subject. A
workspace may hold objects for several subjects: rooms and equipment already
require it, and an organisation workspace will leave the default unset.
`calendar.addresses` is optional: for each subject, the calendar addresses
that identify that particular in imported events, so that every importer maps
the same attendee to the same subject URI (see Parties on import). No object's
hash depends on it.

Tools find the workspace by `--workspace`, then `$INTENTIONS_WORKSPACE`, then
the nearest ancestor directory containing `intentions.yaml` or a
`.intentions` pointer file holding a path.

### `intentions.md`

An optional prose file for agents and people: the activity terms in use, which
tags won when two overlapped, what the workspace is for. It has no schema and
validation does not read it. It is the natural home for the terminus
convention: a **Termini** heading saying that a terminus is titled as a
practice the person chooses to keep doing, not as who they are and not as a
task, and that the tests are whether it could ever be done and whether it is
for something further, so that a harness reads it before it drafts one.
The activity vocabulary itself is not fixed by this specification: terms are
lowercase kebab-case, matched by exact equality, never rejected for being
unknown, and reported at info level when only one object uses them.

### `index.yaml`

A derived cache of the object files, never the reverse. Each entry carries the
object's id, type, subject, file path, projection version, `retired.kind` if
any, and the ids of its outbound references, and nothing not derivable from
the file. It is regenerated by `index`, verified by `index --check`, committed
alongside the objects, and resolved on merge conflict by regeneration. A reader
that finds the index and a file disagreeing uses the file, and validation
reports the drift as a warning.

### Validation

`validate` checks the whole workspace and exits non-zero on any error: an id
that is not a UUIDv7, under `intentions/0.3` a file not at the path its id
derives, naming that path and `migrate`, one id with files at two paths, dangling
references, unknown `serves` roles, cycles, unparseable EDTF or ISO 8601
values, unknown retirement kinds, `superseded` without `superseded_by`,
duplicate active instances for one occurrence, an intention or availability
with no author, `firm` on an intention whose `source` carries a harness and
which has no `firmed_under`, `firmed_under` naming anything but an active, firm
policy of the subject, `auto_select` or `auto_firm` on an intention that is not
a terminus, `cadence` on an object whose window has no calendar anchor, under
`intentions/0.3` `cadence` on an unretired intention whose window is open at the start, `habit`
on an intention without `cadence`, `habit` in an `intentions/0.1` workspace
(the fix is `migrate`), a sub-day RRULE part in `cadence`, a
fractional duration on an all-day placement, `firmed_under` on a terminus, a
desire carrying any temporal or deontic field of an intention, a desire
`serves` entry with any role but `for-the-sake-of`, `adopted` without
`adopted_as` or `adopted_as` naming anything but an intention, `superseded_by`
on a desire naming anything but a desire, `fulfilled` on a terminus,
`superseded_by` on a terminus naming or listing anything but a terminus of its
subject, a list-valued `superseded_by` on anything but a terminus or with
fewer than two entries or a repeated one, `transparent` on a commitment born of a resolution, `external` on an intention
with no `placement` or with `parties`, two intentions carrying the same
`external`, an imported commitment naming an intention whose subject is not
one of its parties, or that has `parties`, or that carries `external`, two
unretired commitments naming one intention, a zone suffix on a placement
`start` that is not a bare IANA name, the critical flag on one, and a zone
suffix on a calendar day or on any datetime but a placement's `start`; and, from
`intentions/0.2` on, an intention that reaches no firm terminus of its own
subject, named with the fix, which under `intentions/0.1` is a warning. It
reports at warning level an unretired intention with an `in-order-to` or
`instance-of` link to an intention retired as `abandoned`, naming the end; a
resolution record whose `selector` names a policy since set tentative or
retired; an intention, retired or not, whose `external` matches an unretired
commitment's, naming both and the two fixes (retire the commitment as
`cancelled` if it is the intention's own hold imported before it was
recognised; clear the intention's `external` if it is a real event that
shares the UID); an adopted commitment whose placement differs from its
intention's, naming both, with adopting again as the fix; a placement whose
offset differs from the one its zone gives at that instant, naming both
offsets, with re-selection as the fix; and a zone the reader's time-zone
database does not know, naming it; and at info level a
terminus that is still tentative, as a draft, under `intentions/0.3` an
unretired instance whose unretired recurring intention no longer yields its
`occurrence`, naming both, since the occasion may now be planned twice, an unretired intention whose
`serves` reaches, through supersession, a terminus superseded by several,
naming the intention, that terminus and its successors, with re-pointing to
the one or ones it is for as the fix, an imported commitment directed
at no one (its only party one particular, naming no intention and sharing no
`external` with one), as something that may be better recorded as an
intention that adopts it, and a workspace holding imported commitments with
no `calendar.addresses`.
Where a write can tell that its result would fail, it refuses; where it can
tell that its result would warn, it accepts and reports the warning. Write-time
refusal is a convenience; validation is the invariant, because files arrive by
merge without passing through any writer.

---

## Design Principles

**The window is the person's, not the clock's.** A window stores what was
said, at the precision it was said, and is collapsed to clock time only at
resolution, by a resolver whose timezone is its own. Nothing in this format
writes a computed bound. What this forbids is losing what was said and why,
not placing early. A placement keeps the window and the serves chain beside
it, so a person may take one as soon as they want to stop carrying the
question, and a tentative placement is the expected state of most plans: a
plan made is a plan the mind lets go of, whether or not it is done yet.
Placement is relief; stability is commitment. The firm slot is what comes
last. The calendar's error is not the early slot but the invented one, a
block that pretends to be firm and carries no reason.

**Intention is not commitment.** An intention involves no other party and is
the person's alone. A commitment interlocks with others and hands off to
iCalendar. The two are different speech acts with different lifecycles, and
conflating them is how a calendar fills up with other people's time.

**A terminus is a practice, not a task.** The chain of in-order-to references
ends in what the person chooses to keep doing for its own sake, and it is
titled that way: *following through*, never *follow through on the pack* and
never *being someone who follows through*. The test is whether the title could
ever be done. A terminus has no window and no duration and is never finished,
as an activity is never finished while a movement ends when it arrives, so a
title that could be finished names a task. A title that names who the person
is names an identity, and holding oneself as a fixed thing is what Sartre
calls bad faith: a person is what they make of themselves, and can always
choose again. The format already treats a terminus that way. It is inert until
the person firms it by their own act, no one else can firm it, and
supersession and splitting are how it is chosen again; the wording says what
the machinery does. Nor is upkeep a terminus where it is for something
further: what it is for is the practice, and only the person can say so. An
intention read at the level of what it is for resists
reconsideration better than one read at the level of how it is done, and the
chain up to a terminus is the instrument of that reading. Validation never
rejects a terminus for its wording.

**The why is the price of entry.** An intention cannot stand without the
terminus it is for, as a DKF claim cannot exist without the particular it is
about. A workspace's first act is a terminus, and a harness's first question
is what the person means to keep doing, for its own sake. That is the right
first question, and the cost of capture is the point: this format does not
hold an intention the person cannot say the point of. An unserved intention is
a warning under `intentions/0.1` and a refusal from `intentions/0.2` on, and a
terminus grounds nothing and authorises nothing until the person, by their own
act, has made it firm. A want that has not earned a why is a desire, not an
intention: it sits in the inbox with no standing until the person adopts it or
lets it go.

**Resolution is a function.** Given the workspace, `intentions.yaml`, and a
`now`, the candidate set and its order are determined: the range is bounded
by now and the horizon, starts lie on a grid, capacity is consumed, and the
checks are pairwise. Two implementations produce the same candidates, which
is the only sense in which they can be said to agree about an operation.

**Flags, never decisions.** Resolution ranks and the person selects. A clash
is surfaced and the person acknowledges or does not. A party's status changes
by that party's act. Software here proposes; it does not resolve on anyone's
behalf, except under a policy the person holds and that names itself on the
act.

**Every object says who wrote it.** A harness may draft. It may not make an
intention firm, select a placement, or accept a commitment without either the
person's direct act or a policy they hold. Authorship is the axis on which
a schedule is authentic or imposed, and the format keeps it visible.

**Live state is mutable; events are appended.** Unlike DKF, whose claims are
epistemic history and therefore immutable, these objects are what a person
currently intends and are edited in place. What happens to them is recorded
and never rewritten.

**Compose by reference, never by shared schema.** ISO 8601, RRULE, RFC 9253
and EDTF are borrowed as grammars. iCalendar and JSCalendar are linked by a
uid. A DKF claim may cite an object here by id; an episode names nothing
here. No other system's object model is embedded here and this format's is
embedded in none, so it can be adopted alone.

**Files over databases.** The canonical store is a directory of YAML files in
a git repository. The index is a cache of the files, never the reverse.

---

## Status

v0.1 of this specification was declared on 2026-09-23 at the tag `v0.1`, the
text the first implementation read and implements as `intentions/0.1`. v0.2
was declared on 2027-01-01 at the tag `v0.2`. This text is the
`intentions/0.3` draft. The object and record types, identifier
format, field sets and canonical order, the projection and its hashing, the
serves graph and its roles, the WINDOW anchor forms and their admitted
vocabularies, the resolution ranking and the flag kinds are believed settled
and are backed by a reasoning chain in a companion knowledge workspace. A
first implementation, [intentions-cli](https://github.com/nodelogicau/intentions-cli)
(now v0.22.0), has been written from this text and has raised thirty-three
issues where it was ambiguous or silent, recorded in its
[SPEC-FEEDBACK.md](https://github.com/nodelogicau/intentions-cli/blob/main/SPEC-FEEDBACK.md).
Thirty-one are settled in the text as it now stands, five of them
differently from what the implementation chose. Two are open:
[#52](https://github.com/nodelogicau/intentions/issues/52), on re-importing one
occurrence of a recurring event, and
[#53](https://github.com/nodelogicau/intentions/issues/53), on which instances
migration may delete. 0.2 breaks files in four
ways, each deferred to it by the text: a commitment's `origin` is a plain
value with a sibling `resolution`; availability's `duration` is `capacity`
and its `conditional` is `activities`; and an intention that reaches no firm
terminus is refused rather than warned about. A 0.1 workspace is read as it
is until its owner migrates it (see Migration), which is refused while any
intention is unserved, so the walk up to termini comes first. `habit` joined
the 0.2 projection after files carried the string (see Versioning), so a
reader that predates it must be upgraded before anyone sharing the workspace
sets `habit`. Likewise a reader that predates an intention's `external` keeps
it as an unknown key and would import a calendar hold back as a commitment,
so every reader of a shared workspace must be upgraded before a harness
writes holds. A workspace whose harness wrote holds before that, or was read
by an older importer, may already hold a hold imported as a commitment; once
the reader reports the warning for an intention and a commitment sharing a
link, run `validate` to find them. The mapping from an event's participants to
`parties` was unstated until Parties on import, so an importer that guessed
differently will give an existing imported commitment new `parties`, and a
new version, on its next import; acknowledgements naming it lapse, as for
any re-import change. A reader that predates adopting may report a clash
between an adopted commitment and its own intention, so every reader of a
shared workspace should be upgraded before anyone adopts. A placement's zone
moves no projection and applies under 0.1 as well, but a reader that predates
it rejects a zoned `start` as an unparseable datetime, so every reader of a
shared workspace must be upgraded before a writer emits one. A reader that
predates a terminus superseded by several expects a single id in
`superseded_by` and may reject the list or misread it, so every reader of a
shared workspace must be upgraded before anyone splits a terminus.

0.3 breaks workspaces in three ways. An occurrence has no file until someone
acts on it, so `generate` is refused, and anything that counted or read
instance files finds only the ones that say something. A recurring intention
must have a start. And objects are filed by month, so a script that lists
`intentions/*.yaml` finds nothing. No projection changes. A 0.2 reader refuses
a 0.3 workspace, as it must: its next resolution would write every occurrence
back to disk. So every reader of a shared workspace must be upgraded before
anyone migrates it. intentions-cli reads and writes 0.3 from v0.22.0.

The text now says it stands alone (see [Conformance](#conformance)). This
changes no file and no behaviour: `reference` was never resolved, and every
value written as a DKF claim id is still a valid `reference`. Earlier text said
an episode could name an object here as its occasion; episodes has since
dropped that field, and the text here no longer describes it.

Deferred from this version, deliberately:

- **Federation.** Scope visibility is defined within one workspace. Reading
  another workspace's availability, and how commitments travel between
  workspaces (most likely as iCalendar or JSCalendar over iTIP rather than as
  this format at all), are undesigned.
- **A retrospective record.** What was actually done against an intention is
  not recorded here. Another format can hold it: the
  [episodes](https://github.com/nodelogicau/episodes) format, an early draft,
  records what happened, and whether it fulfilled the intention is a DKF claim
  citing both. Neither is needed here, and this format cites neither.
  Whether a workspace that keeps no such record needs something minimal of
  its own is open.
- **Presence.** Where a subject will be, independent of what they have
  capacity for. Not an availability: capacity unions, whereabouts intersects,
  and making every location-bearing availability constrain would turn two
  overlapping capacities at different places into nothing. If added it is a
  `PRESENCE` object with subject, window, cadence, a required `location` list,
  and a validity horizon, but no capacity or activities. It supplies nothing;
  it narrows the location set of every candidate its window covers, absent
  meaning anywhere. A placement outside every covering presence would be a
  new flag kind, `presence-clash`, reported on both objects. Not supported;
  place rides on capacity.
- **The policy condition grammar.** `auto_select` and `auto_firm` admit
  `max_duration` and `stability`; further terms await a use.

[`intentions-bench`](https://github.com/nodelogicau/intentions-bench) measures
any implementation as a system with an agent on scripted scenarios: whether a
remark lands on the right rung, whether a window is kept as the person said
it, and whether the agent leaves to the person the acts that are theirs. It
depends only on this specification and MCP; its results are not normative.
Its first report, on intentions-cli 0.16.0 with Claude Haiku 5.5 as the agent,
is in its [`reports/`](https://github.com/nodelogicau/intentions-bench/tree/main/reports).

Feedback on the object model, field names, and missing cases is the most
valuable contribution at this stage.

---

## Reference Tool Set

A harness reaches an implementation through tools, and a skill written
against one implementation should work against another. This section names a
reference set: one tool per operation, grouped by the object it acts on and
named after the verb. The names are a reference, not a requirement. An
implementation MAY expose its operations under other names; one that exposes
a name listed here SHALL keep that tool's semantics and accept its parameters
as stated, so that skills and prompts transfer. The set is what
[intentions-cli](https://github.com/nodelogicau/intentions-cli) v0.22.0
exposes over MCP, verified against the binary rather than its documentation.

Parameters are typed after this specification's own structures. A `window` is
`{calendar, clock, relative: {target, relation, gap: {min, max}}}` with every
part optional; a `duration` is an ISO 8601 string or `{nominal, min, max}`;
`serves` is a list of `{id, role}`; `source` is `{author, harness, model}`;
identifiers are the prefixed ids defined above. A parameter marked `?` is
optional. A tool's result is the same JSON as the implementation's
non-interactive output for the verb, and its shape is the implementation's.
Every refusal a verb makes, the tool makes.

Under `intentions/0.3`, a tool that takes an intention's id to act on, resolve,
show or refer to also accepts an *occurrence address*,
`<recurring id>@<occurrence>`, such as
`int_01a06d10-4c2e-7a91-b3f0-2d8e1a7c5b44@2026-09-15`. A write through an
address returns the id of the instance it wrote or acted on. An address is
never written to a file.

**Desire.**

| Tool | Parameters | Does |
|---|---|---|
| `desire_add` | `title`, `subject?`, `activity?`, `description?`, `location?`, `parties?`, `reference?`, `serves?`, `source?`, `timestamp?` | Record a want the person expressed; no why required. |
| `desire_edit` | `id`, any of the above, `clear?` | Change fields; the version changes only when `serves` does. |
| `desire_adopt` | `id`, `duration?`, `window?`, `source?`, `timestamp?` | Write the intention, then retire the desire as `adopted` naming it; refused where the result would be a terminus. |
| `desire_retire` | `id`, `kind`, `reason?`, `source?`, `superseded_by?`, `timestamp?` | Append a retired record: `abandoned` or `superseded`; `adopted` is refused. |
| `desire_show` | `id` | One desire with its version and its terminus. |
| `desire_list` | `subject?`, `retired?` | Desires, active by default. |

**Intention.**

| Tool | Parameters | Does |
|---|---|---|
| `intention_add` | `title`, `subject?`, `duration?`, `window?`, `policy?`, `activity?`, `auto_firm?`, `auto_select?`, `cadence?`, `description?`, `habit?`, `location?`, `parties?`, `preference?`, `reference?`, `serves?`, `source?`, `stability?`, `timestamp?` | Create an intention; a terminus when it has no window, duration or `serves`. Anything else should serve one. |
| `intention_edit` | `id`, `title?`, `subject?`, `duration?`, `window?`, `policy?`, `activity?`, `auto_firm?`, `auto_select?`, `cadence?`, `clear?`, `description?`, `external?`, `habit?`, `location?`, `parties?`, `preference?`, `reference?`, `serves?`, `source?`, `stability?`, `timestamp?` | Change fields, `clear` removes them; the version changes when the projection does. |
| `intention_firm` | `id`, `policy?`, `source?` | Set stability to firm; a harness must name a policy. |
| `intention_retire` | `id`, `kind`, `reason?`, `source?`, `superseded_by?`, `timestamp?` | Append a retired record with a kind. On a terminus `superseded_by` may be a list. |
| `intention_show` | `id`, `now?` | One intention with its version, its resolved serves targets and its flags. |
| `intention_list` | `subject?`, `activity?`, `instances_of?`, `placed?`, `recurring?`, `retired?`, `stability?`, `unplaced?` | Active intentions that have files, filtered. |

**Availability.**

| Tool | Parameters | Does |
|---|---|---|
| `availability_add` | `title?`, `subject`, `capacity`, `window`, `cadence?`, `activities?`, `description?`, `location?`, `scope?`, `source?`, `timestamp?`, `valid_until?` | Declare a subject's capacity within a window. |
| `availability_renew` | `id`, `source?`, `valid_until` | Extend the validity horizon. |
| `availability_supersede` | `id`, `title?`, `subject?`, `capacity?`, `window?`, `cadence?`, `activities?`, `description?`, `location?`, `reason?`, `scope?`, `source?`, `timestamp?`, `valid_until?` | Retire and replace with changed terms. |
| `availability_retire` | `id`, `kind`, `reason?`, `source?`, `superseded_by?`, `timestamp?` | Append a retired record. |
| `availability_list` | `subject?`, `activities?`, `now?`, `retired?`, `scope?` | Availability, filtered. |

**Commitment.**

| Tool | Parameters | Does |
|---|---|---|
| `commitment_accept` | `id`, `party?`, `source?` | Record a party's own answer; no policy, nothing inferred. |
| `commitment_decline` | `id`, `party?`, `source?` | Record a party's own answer; no policy, nothing inferred. |
| `commitment_cancel` | `id`, `reason?`, `source?`, `timestamp?` | Cancel and free the intention it was for. |
| `commitment_adopt` | `id`, `intention`, `now?`, `source?` | Adopt an imported commitment for an intention: the RESOLUTION record, the placement, the link. |
| `commitment_show` | `id`, `now?` | One commitment with its intention and flags. |
| `commitment_list` | `party?`, `cancelled?`, `intention?`, `status?` | Commitments, filtered. |

**Resolution.**

| Tool | Parameters | Does |
|---|---|---|
| `occurrences` | `from?`, `to?`, `now?`, `recurring?` | What recurring intentions yield, with the instance's id where there is one; writes nothing. |
| `generate` | `horizon?`, `now?`, `recurring?`, `source?` | 0.1 and 0.2 workspaces only: write the instances within the horizon. Refused under 0.3, naming `occurrences`. |
| `resolve` | `id`, `limit?`, `now?`, `scope?`, `source?`, `step?` | Rank candidate placements, each `start` carrying the zone resolved in; writes nothing. |
| `select` | `id`, `candidate?`, `policy?`, `now?`, `replace?`, `scope?`, `source?` | The recorded act: the RESOLUTION record, the placement, a commitment when parties are involved. |
| `unresolved` | `subject?`, `now?`, `scope?` | What still awaits a placement, and why; writes nothing. |

**Consistency.**

| Tool | Parameters | Does |
|---|---|---|
| `check` | `ids?`, `now?`, `scope?` | Every flag; writes nothing. |
| `acknowledge` | `id`, `kind`, `counterpart?`, `now?`, `reason?`, `source?` | Record that the person has seen a flag and is proceeding. |

**Workspace.**

| Tool | Parameters | Does |
|---|---|---|
| `bounds` | `id?`, `calendar?`, `clock?`, `hemisphere?`, `now?`, `timezone?` | Clock-time bounds of a window; writes nothing. |
| `validate` | — | Check the whole workspace. |
| `workspace_status` | — | Where the server is bound and what the workspace holds. |
| `migrate` | `prune?` | Move a workspace to 0.3. From 0.1: rewrite shapes and names, recompute versions, carry acknowledgements across, refuse while any intention is unserved. From 0.2: move files into month directories, refuse while a recurring intention has no start; with `prune`, delete instances that say nothing beyond their rule. On a 0.3 workspace: move misplaced files. |

Eight of these carry the format's rules into a tool call, and an
implementation that exposes their names SHALL keep them:

- **`select` is the recorded act, and `resolve` chooses nothing.** `select`
  takes exactly one of a person's `candidate` index or a harness's `policy`
  id, refuses a call with both or neither, and honours a policy only where it
  names a firm terminus of the subject carrying `auto_select` whose condition
  the intention satisfies. A tentative policy is refused, and the refusal
  names the draft and the act that firms it.
- **`intention_firm` refuses a harness without a policy.** A call whose
  `source` carries a harness must name, in `policy`, an active, firm terminus
  of the subject carrying `auto_firm` that the intention satisfies, and the
  write sets `firmed_under`; a tentative policy is refused by name. A call with no harness firms by the person's own act. On a
  terminus it refuses any policy and any harness, so a terminus is firmed only
  by the person.
- **`intention_edit` sets `habit` only by the person's act.** A call whose
  `source` carries a harness and sets `habit` is refused, whatever policy it
  names, and the refusal names the act as the person's. A call that clears
  `habit` is accepted from any source.
- **`intention_retire` guards termini.** On a terminus it refuses `fulfilled`,
  a `superseded_by` that is not a terminus of the same subject or a list of
  two or more distinct ones, and any retirement that would leave a served
  intention with no firm terminus, naming those intentions and the
  alternatives of setting it tentative or superseding it with one or more
  termini, at least one firm. It refuses a list on anything but a terminus,
  and a split's result names each dependent left resting on it. It refuses a
  harness, except on a tentative terminus whose own `source` carries one.
- **`commitment_accept` and `commitment_decline` take no policy.** They set
  only the named party's own entry, defaulting to the workspace's subject, and
  nothing infers a status: the tool records what the person said.
- **`unresolved` lists what still awaits a placement, and why.** Every
  unretired, unplaced intention that could take a placement, neither a
  terminus, a recurring intention, a dormant instance of a habit, nor an
  intention that only holds others together, and
  under `intentions/0.3` every occurrence in view, by its address, each with a
  status from a dry resolution:
  `ready` with the candidate count and best rank, `blocked` on a relational
  target without a placement, `no_candidates` with the resolver's reason,
  `incomplete` when duration or window is missing, or `unresolvable`. It is
  the inventory of intentions still carried without a plan, and it writes
  nothing. An intention only holds others together when it has neither
  duration nor window and an unretired intention, recurring or not, serves it
  `in-order-to`, directly or through an end that it superseded. It is listed
  as `incomplete` again when nothing serves it or when it gains one of the
  two fields. One in a `serves` cycle is always listed.
- **`desire_adopt` writes the intention first.** It creates the tentative
  intention from the desire and the supplied duration and window, then
  appends the desire's `adopted` retirement naming it, returns both ids, and
  refuses a desire already retired. It also refuses a bare adoption, one
  whose desire serves nothing and which supplies neither duration nor
  window, naming what is missing: a terminus is declared, not adopted.
- **`commitment_adopt` is the person's selection.** It takes no policy and
  records `selector: person`, with any harness in `source.harness`. It refuses
  a commitment that is retired or not imported, an intention that is retired,
  has `parties`, carries `external`, is already named by another unretired
  commitment, or whose subject is not among the commitment's parties, naming
  which. It writes the RESOLUTION record, the intention's placement and the
  commitment's `intention` as one act, and lists anything else displaced.

---

## References

**Dialectical Knowledge Format (DKF).** The format this one composes with for
what is believed, including what a person takes their record to show, and
whose conventions (file-per-object YAML,
prefixed UUIDv7 ids, canonical field order, `source`, derived index,
review through git) were copied by agreement and are restated here in full,
so that nothing here requires reading it. Copies can drift apart, and a
difference between the two is a finding to check, not a rule inherited.
[Specification](https://github.com/nodelogicau/particulars) ·
[particulars.fyi](https://particulars.fyi), a visual introduction ·
[particulars-cli](https://github.com/nodelogicau/particulars-cli), the
reference implementation.

**Episodes.** A format for what happened: episodic memory that keeps its
standpoint. An episode names nothing here and this format cites no episode;
a DKF claim about what was done may cite both. An early draft.
[Specification](https://github.com/nodelogicau/episodes).

**Standards borrowed as grammars.**
[RFC 9562](https://www.rfc-editor.org/rfc/rfc9562) UUID version 7 ·
[RFC 3339](https://www.rfc-editor.org/rfc/rfc3339) timestamps ·
[RFC 9557](https://www.rfc-editor.org/rfc/rfc9557) time-zone suffixes for a
placement's zone ·
[ISO 8601](https://www.iso.org/iso-8601-date-and-time-format.html) durations ·
[EDTF](https://www.loc.gov/standards/datetime/), the Extended Date/Time
Format (ISO 8601-2), for calendar anchors ·
[RFC 5545 §3.3.10](https://www.rfc-editor.org/rfc/rfc5545#section-3.3.10)
RRULE for cadence ·
[RFC 9253](https://www.rfc-editor.org/rfc/rfc9253) temporal relations for
relational anchors ·
[RFC 8785](https://www.rfc-editor.org/rfc/rfc8785) JSON Canonicalization
Scheme for the projection hash ·
[RFC 5870](https://www.rfc-editor.org/rfc/rfc5870) `geo:` URIs, admitted as
locations.

**Calendar formats composed with by reference.**
[RFC 5545](https://www.rfc-editor.org/rfc/rfc5545) iCalendar ·
[RFC 8984](https://www.rfc-editor.org/rfc/rfc8984) JSCalendar ·
[RFC 5546](https://www.rfc-editor.org/rfc/rfc5546) iTIP.

**Philosophical sources.** Martin Heidegger, *Being and Time* (1927), on
clock time versus lived temporality (Division II §§78–81), the referential
totality of in-order-to and for-the-sake-of (Division I §§14–18), and
repetition (Division II §74). Michael Bratman, *Intention, Plans, and
Practical Reason* (1987), on intentions as partial plans, reconsideration,
and self-governing policies. John Searle, *Speech Acts* (1969) and
*Expression and Meaning* (1979), on the assertive/commissive distinction and
felicity conditions that separate availability from intention and forbid
software from setting a party's status. Jean-Paul Sartre, *Being and
Nothingness* (1943), on bad faith (Part One, ch. 2) and the fundamental
project (Part Four), and *Existentialism Is a Humanism* (1946), behind titling
a terminus as a practice rather than an identity. Aristotle, *Metaphysics*
Θ.6, on activity that is never finished as against movement that ends, behind
the test of whether a terminus could ever be done.

**Psychological sources.** Kentaro Fujita, Yaacov Trope, Nira Liberman and
Maya Levin-Sagi, "Construal levels and self-control", *JPSP* (2006), on why
the chain up to a terminus matters. E. J. Masicampo and Roy Baumeister,
"Consider it done! Plan making can eliminate the cognitive effects of
unfulfilled goals", *JPSP* (2011), on plan-making freeing the mind, behind
placing early. Peter Gollwitzer, "Implementation intentions: strong effects of
simple plans", *American Psychologist* (1999), and Gollwitzer and Paschal
Sheeran's meta-analysis (2006), on decisions closed in advance, behind
policies and firmness. Daryl Bem, "Self-perception theory" (1972), on
inferring one's own attitudes from what one did, behind the return path
through episodes and DKF.

---

## License

The specification is released under [CC0 1.0 Universal](LICENSE). Reference
implementations are released under the MIT License. You are free to implement
the format without restriction.
