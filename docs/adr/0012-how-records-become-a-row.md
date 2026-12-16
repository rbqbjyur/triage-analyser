---
status: accepted
date: 2026-12-07
---

# How records become a row

## Context and Problem Statement

This decision is for the analyser's planned pipeline, in work and not
yet released. One row of the timeline stands for one action, such as a
program running or an account logging on. The Eric Zimmerman tools
write records, and one action can leave records in several artefacts,
while one record can show more than one action. The analyser joins the
records of each action into one row, takes the row's values from them
once, and tests indicators, techniques, criticality and noise on those
values (ADRs 0005, 0008).

An examiner will ask:

- on what grounds two records were put in one row, and whose
  knowledge that rests on;
- which time a row is sorted by when its records hold several;
- what happens when a row's records give different values;
- where a value on a row came from when it is not in the row's own
  records;
- how a date window treats an action whose records fall either side
  of a bound;
- how a pattern across several actions, such as many failed logons
  from one source, is shown.

## Considered Options

What decides that records belong to one action:

- Rules of the analyser's own: records that share a value within a
  fixed time of each other, a record fitting two actions given to the
  nearer one.
- The knowledge base's statements of how each action's records relate
  (the values they share, such as a logon ID, their order and timing,
  each record's role, how two occurrences of one action are told
  apart), which the analyser's rules carry.

A record that holds several times, such as a file record holding a
file's creation, modification and access times:

- One row for the record.
- One row for each action it shows.

A joined row's time:

- The earliest time among its records.
- The time the knowledge base ranks as the action's own for that kind
  of action.

Values from a record of another action, such as the logon session
behind a process start:

- The account only, for attribution.
- Every value the cross-reference gives, marked as coming through it.

A date window and an action at its edge:

- Widened by the analyser so that records of an action just outside
  it can join.
- Taken exactly as the analyst gives it.

A condition over several actions:

- Every row of the group that meets it is marked.
- Only the row that reaches the count is marked.
- One row of its own for the group, as rule engines write an alert.

A record an action can have but a row lacks:

- Listed on every row that lacks it.
- Not shown on the row; tested only where the knowledge base states
  that the absence is itself a tell.

## Decision Outcome

Chosen options: the knowledge base's statements of how records relate,
carried by the analyser's join rules; one row for each action a record
shows; the time the knowledge base ranks as the action's own; every
value a cross-reference gives; the date window taken exactly; every row of a group
marked; an absence tested only as the knowledge base states it.
Because how the records of an action relate is a fact about artefacts,
which is the knowledge base's to research and state, so rules of the
analyser's own making would be guesses presented as joins; because the
earliest of several times can be when a record was written, not when
the action happened; because a value reached through a cross-reference, such as
the address a logon came from, is part of what the analyst needs to
read the action; because the analyst who sets a date window sets its
margin too; because a row stands for one action, and a pattern is made
of the rows that show it; and because a list of what a row lacks would
repeat on most rows and give the analyst nothing to act on.

- **Join rules** are data, one table in the script beside the noise
  rules, each with a name of the analyser's own and the knowledge it
  was written from, with its certainty and the knowledge base's point
  in time. What a rule states is the knowledge base's; the analyser
  decides only how rules are written down and applied, and its rules
  take their final form from the knowledge base's answers. Where the
  knowledge base does not state how an action's records relate, the
  release names the knowledge gap (ADR 0003); the analyser has no rule
  of its own in its place. The run log and the overview count the rows
  each rule made. No parameter turns joining off or adds a rule.
- **A record that shows several actions** gives one row for each,
  each row with its own time. Which of a record's times mark an action
  is the knowledge base's. The record is still counted once in the
  run's reconciliation (ADR 0003): in a kept row where any of its rows
  is kept.
- **Row values** are taken once from a row's records, each value kept
  by the field and kind of record it came from; nothing is chosen
  between records. Records that differ in what tells one action from
  another are different actions, in different rows.
- **The row time** of a joined row is the action's time from the field
  the knowledge base ranks highest for that kind of action, among those
  its records hold; every other time is in Details under its time label
  (ADR 0011 sets a one-record row's).
- **A cross-reference** brings values from a record of another action
  onto a row, each marked as coming through it ("via logon session"),
  and they are tested by indicators and noise rules like any other row
  value (amended 2026-12-16: "link", now the knowledge base's word
  cross-reference). The cross-referenced artefact is named in Source after the row's own, and its
  record in the JSON Lines form's `Records`, marked as cross-referenced.
  That record keeps its own row. Which records are cross-referenced,
  and on what, is
  the knowledge base's.
- **The date window** is taken exactly as given: a record outside it
  joins nothing. ADR 0004's exception stands: records that open, close
  or split an active window, or give a row its account through a
  cross-reference, are used
  from outside the date window, the row saying so, and make no row
  there.
- **A condition over several actions** is tested after each row's own
  indicator test and before any noise rule. Every row of a group that
  meets it has an indicator match: its descriptor expanded, Indicator
  match naming the condition, its techniques and criticality from
  it. The overview
  counts each group once. How such a condition is stated is the
  knowledge base's.
- **A row says nothing of records it lacks.** The overview and the
  list of what was found and not read say what the input held. Where
  the knowledge base states that an absence is itself a tell, it is
  tested as a condition over several records and marks the row.
- **A record read twice**, such as the two readings of a dirty hive,
  is one record before any join, wherever the two agree (ADR 0009).
- **Prior art.** plaso writes one timeline entry for each time of a
  record and joins none; its separation of a record's values from its
  times is the same split as row values and row time. Sigma's correlation rules
  group records by shared fields within a time span; the analyser
  takes no rule format from them (ADR 0008), and a correlation's alert
  row, standing for many records, is not one action.

### Consequences

- A release joins only the actions whose relations the knowledge base
  states; records of other actions make a row only where they are on
  their own a complete foundational set, the rest are counted as not
  in a row, with the reason (ADR 0003), and the release names what it
  lacks (amended 2026-12-12: it read "records of other actions stay in
  rows of their own").
- A wrong join could put another action's values on a row; the
  knowledge base's research, with scenarios run where data is needed,
  is what stands against it, and the JSON Lines form lists every
  record a row joins.
- A record with several times can give several rows that cite the same
  record.
- An action whose records fall either side of a date window bound
  appears without the records outside it; an analyst who wants them
  widens the date window.
