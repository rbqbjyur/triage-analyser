---
status: accepted
date: 2026-11-30
---

# How noise leaves the timeline

## Context and Problem Statement

This decision is for the analyser's planned pipeline, in work and not
yet released. The timeline holds analyst-level actions only: every
record a tool's run keeps (of the event logs, those of the event set)
is read, and noise is then kept off the timeline by noise rules. What counts as noise, and
under which conditions, comes from the artefact knowledge base; how a
rule is written and applied, and what a run says about what it
dropped, is the analyser's. An examiner will ask why records that the
tools wrote are not on the timeline, on what grounds, and how to see
them. Several things make that harder than a list of things to skip:

- a record that is routine on its own can matter in number, such as
  many failed logons from one source;
- what is routine on one kind of host can be unusual on another;
- the knowledge a rule rests on may not be settled;
- a dropped record leaves no row to carry a caveat.

## Considered Options

- Mark noise on the timeline instead of dropping it.
- Drop noise and only count it.
- Drop noise, count it per rule, and keep every dropped row in a file
  of its own beside the timeline.
- For a rule whose knowledge is not settled: drop as for any rule; or
  keep its rows on the timeline with a caveat.
- Let the analyst turn dropping off, or add rules of their own.

## Decision Outcome

Chosen option: noise is dropped from the timeline by rule, counted per
rule, and every dropped row is kept in a noise file beside the
timeline; a rule applies by its condition whatever the certainty of
the knowledge it rests on, and that certainty is shown on the dropped
row in the noise file and in the rule's entry in the overview, with a
line in the Warnings section for each rule whose knowledge is not
settled. Because marking noise on the timeline would leave
the analyst wading through what the timeline is meant to take away;
because counts alone would not tell the analyst which records went;
and because dropping a rule's rows only when its knowledge is settled
would let a grade of certainty decide what the timeline holds, while
the noise file already leaves nothing dropped out of the analyst's
reach.

- A rule applies to a row, after its records are joined into one
  action and after the date window (ADR 0004). A match drops the whole
  row, and each of its records counts as dropped by that rule, unless
  it also sits in a row that is kept, where it counts as in a row.
- Rules are data, one table in the script. Each has a name of the
  analyser's own, the records whose rows it tests, named by what
  identifies them (a Windows event by its channel, provider and ID),
  and conditions on the row values those records gave, all of which
  must hold; a condition may narrow a rule to one kind of record, such
  as a 4624 of one logon type. The row values are taken once from a
  row's records when they are joined, deduplicated, each still known
  by the field and kind of record it came from; no rule reads the
  records again. (Amended 2026-12-02: it read "conditions on the values
  of those records".)
  Each condition is one comparison from a list of named forms (equals,
  one of a set, starts with, ends with, a number at most or at least),
  the same list indicators' conditions use, a form added to it by name
  when a condition needs one, a pattern form among them (amended
  2026-12-12, ADR 0008); no other program's rule language is emulated.
  (Amended 2026-12-15: it read "a closed list of literal forms" and "no
  pattern language is used".) A condition on a value the row values
  lack is not met, so the row is kept.
- Where the knowledge states a count, a rule carries it as a bound:
  the rows that match the rule and share named values, such as the
  account or the source, within a time span, are dropped only while
  the number of records they rest on stays within the bound.
  Past it, every row of the group is kept.
- A rule may hold only on one host role, such as a workstation, a
  member server or a domain controller. The host's role is one of the
  host facts, read
  from the collection with what it rests on. Where a run does not
  establish the role, a rule scoped to a role is not applied and its
  rows are kept.
- A row with an indicator match is never dropped. An event's tie to an
  ATT&CK technique does not override a noise condition: that
  precedence is the analyser's own, since a noise condition is the
  knowledge base's statement of when its records show nothing an
  analyst needs (amended 2026-12-16: it read as if the knowledge base
  set the precedence).
- A rule rests on one answer of the knowledge base. Where it gives no
  answer, or answers that conflict, there is no rule, and the release
  names a knowledge gap.
- There is no parameter to turn dropping off or to add a rule.

### Consequences

- Every drop is accounted for in the run's reconciliation (ADR 0003):
  each record a tool wrote is in a row, filtered out by the analyser
  after the run, dropped by a noise rule, or not in a row with its
  reason.
- The run log counts drops per rule and per tool output, a rule that
  dropped nothing included, and per rule the rows kept because a value
  its condition tests was absent from the row values.
- The overview gives one entry per rule: its name, its condition in
  words, the knowledge it rests on with its certainty, and its count; a
  rule not applied because the host's role was not established is named
  with that reason.
- The noise file holds every dropped row in the timeline's columns,
  with one more naming the rule that dropped it. Its Source names the
  artefacts each row rests on, as the timeline's does, and its JSON
  Lines form gives each record's place in the kept tool output
  (amended 2026-12-07, ADR 0011, where it had said that its source
  references locate each record in the kept tool output; no output
  is hashed: amended 2026-12-07, ADR 0009).
- A drop resting on knowledge that is not settled carries its caveat
  on its row in the noise file, and the Warnings section has one line
  per such rule, with its count.
- Each rule records the knowledge it was written from, in words, with
  its certainty and the knowledge snapshot's point in time; the run log
  and the overview name that point in time.
- An analyst who doubts a rule reads its rows in the noise file; the
  timeline itself cannot be widened to include them.
