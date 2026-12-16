---
status: accepted
date: 2026-12-02
---

# Indicator matches, techniques and criticality from conditions on a row

(Amended 2026-12-16: it was titled "Known-bad, techniques and priority
from conditions on a row". The knowledge base's words "indicator
match" and "criticality" replace the analyser's placeholders
"known-bad" and "priority" throughout.)

## Context and Problem Statement

This decision is for the analyser's planned pipeline, in work and not
yet released. The analyser is an aid for the first hour of an
incident: it keeps noise off the timeline it makes of one host's
records and brings forward what an analyst should look at first. It
does not do the analysis or write the report. Three things decide what
is brought forward:

- indicator matches: what in the input matches an indicator, a
  condition the knowledge base holds as a sign of bad behaviour, or a
  case indicator the analyst gives;
- the ATT&CK techniques a row is tagged with;
- the order in which an analyst can sort rows so that leads come first.

Detection rule sets such as SigmaHQ's and Hayabusa's already describe
bad behaviour, in Sigma's rule format. The analyser takes its artefact
knowledge from a curated knowledge base, which takes such rule sets in
among its sources and converts their rules into conditions of its own.
An examiner will ask why the analyser runs no Sigma rules, why a row
carries the techniques it does and no others, what its ordering rests
on, and whether it ever says a host is clean.

## Considered Options

- Where indicators come from: the knowledge base's conditions alone;
  those and case indicators given at run time.
- Detection rules: an evaluator of Sigma's rule format written in
  PowerShell; rules translated into the analyser's own form, carrying
  the rule authors' attribution on every match; the knowledge base's
  own conditions only, the rule sets among its sources; the knowledge
  base's conditions, those it converts from the rule sets included
  (added 2026-12-16); programs made for attack only.
- Which techniques a row carries: every technique tied to any of its
  kinds of record; those whose tie's condition holds on this row; those
  of rows with an indicator match only; and for each, all shown or a
  ranked few.
- What brings leads forward: a threshold on the knowledge's
  certainty; a number score; ordered categories of how likely a row is
  to be a tell.
- How a match that cannot be tested on a row shows (added 2026-12-16):
  in the overview only; one caveat on the row for each indicator; one
  caveat on the row for each field the row's record left out.
- Whether the overview gives the host a state of its own.

## Decision Outcome

Chosen option: a row's indicator matches, techniques and criticality
all come from conditions the knowledge base states, tested on the
row's own values in the analyser's own form; detection rule sets reach
the analyser only through the knowledge base, as the conditions it
converts them into; the analyst may add case indicators; and every
row carries a criticality, one of the knowledge base's levels, by
which leads can be sorted first. Because an evaluator of another
program's rule format is a second interpreter to keep in step with
that format, which the project's coding rules refuse; because rule
content the analyser copied itself would bring a second source of
knowledge, beside the knowledge base and outside its certainty, while
what the knowledge base converts carries its certainty and its
source's terms (amended 2026-12-16: the rule sets were not used beyond
the knowledge base's own conditions); because a technique tied to a
kind of record would put on every row made from that kind everything
the kind can show; because a search of the timeline misses the rows a
noise rule dropped, while a case indicator is tested before any noise
rule; because a number score would claim a precision the analyser does
not have; and because what an analyst needs is not how certain the
knowledge is but how far this particular thing calls for review.
A match that cannot be tested shows once for each field the row's
record left out, because the missing field is what the analyst needs
to know; one line for each indicator it left untested would bury the
row's other values under consequences of that one fact (added
2026-12-16).

- An indicator is a sign of bad behaviour of any kind the knowledge
  base's sources describe, a program made for attack being one kind
  among them; others are, for instance, a system process run from a
  folder other than its own. Every kind of indicator the knowledge base
  holds is used, those it converts from detection rules included
  (amended 2026-12-16). An indicator is tested on the row values, taken
  once from the records of its action when they are joined into its
  row, so a process start carries its parent's values where its records
  give them, and before any noise rule drops a row (ADR 0005). The
  conditions use one list of named forms, those the knowledge base's
  conditions need, a pattern form among them where a condition needs
  one, applied by the same evaluator as the noise rules; no other
  program's rule format is emulated. Noise rules use the same list
  (amended 2026-12-12: it read "Noise rules keep their forms"; amended
  2026-12-15: it read "one closed list of literal forms" and "no
  pattern language is used").
- A match is matched, not matched or unknown, as the knowledge base
  reads an indicator on a row (added 2026-12-16). An indicator applies
  only to a row holding a record of a kind it tests: a row of another
  kind gets nothing from it. A test that reads a field the row's record
  left out is unknown, never a no-match. The row then carries one
  caveat for each such field, naming the field and how many indicators
  it left untested (`parent name not held: 4 indicators not tested`),
  never one for each indicator; which indicators, in the JSON Lines
  form, and the overview counts, for each indicator, the rows it could
  not be tested on.
- A program is matched by its name, never by a file hash: it is as
  noteworthy in every artefact that names it as in one that records its
  hash.
- A technique is on a row when the knowledge base ties it to the row's
  action, to one of its records, or to an indicator the row matches,
  and the tie's own condition holds on the row's values. Every such
  technique is shown, the strongest tie first, as the knowledge base
  rates it; none is cut to keep a top few.
- Every row has a criticality, one of the knowledge base's five levels
  (Sigma's: informational, low, medium, high, critical), rating how far
  the row, its action with its values, calls for an analyst's review:
  how strongly it indicates malice, and how common it is on a host of
  its role. A kind of action can be common while one row of it, with
  its values, is not: running a program is common, running a credential
  theft tool is not. The knowledge base states a criticality on each of
  its conditions, by host role; how common an action is on a host of
  its role is asked of it as such conditions. A row's criticality is
  the highest that any of its matches earns (amended 2026-12-16: a
  priority, one of a set of ordered categories agreed with the
  knowledge base, which a row's action could also earn).
- A row of which nothing is stated has the criticality "not stated".
  It is never shown as low or as informational: only known noise is
  kept off the timeline, never the unknown. Each criticality value
  carries an order prefix, so that sorting the column as text, in
  ascending order, puts the top level first and "not stated" last. The
  timeline is in order of row time until the analyst sorts it.
- Case indicators are given in an optional UTF-8 text file on the
  command line, never prompted for: one literal value per line, such as
  a file name, an address or an account (no file hashes), with blank
  lines and lines starting `#` skipped, compared without regard to case.
  A case indicator matches a row's value when equal to it whole, or to a
  path's last part. A row matching one has an indicator match, is never
  dropped by a noise rule, and is critical. A file that cannot be read,
  or a line holding a control character, is refused before the run
  starts.
- A match shows on its row: its techniques; its descriptor, the
  action's own expanded, by a prefix, an addition or a change, with what
  it matched, such as the indicator's behaviour or the name matched, for
  an indicator and a case indicator alike, as a sign of that behaviour,
  never as proof that it happened; its criticality; and which indicator
  or case indicator it matched. The descriptor is what an analyst reads
  first on a row, so the match shows there and not only in a column of
  its own. It is not repeated in the Warnings section: a match is a lead
  in the evidence, not a doubt about the run's results.
- The overview gives the number of rows on the timeline, the number of
  rows with an indicator match (added 2026-12-12: the console's counts
  are taken from these, ADR 0003), the number of rows at each
  criticality level, "not stated" among them, each case indicator
  matched, with its number of rows, and each not matched, and what was
  searched: what the run made rows of, within the date window (ADR
  0004), not the whole collection. It lists no rows and gives the host
  no state of its own: a run with no indicator match never says a host
  is clean.

### Consequences

- What the knowledge base does not yet state (a condition, a tie's
  condition and how strongly it shows its technique, a criticality) is
  asked of it; a release whose design needs it waits for the answer,
  unless the owner ships it with the knowledge gap named (ADR 0003).
- A condition that needs several actions together, or a count over
  time, cannot be tested on one row's values. How such a condition is
  stated is asked of the knowledge base; the analyser tests it over the
  rows of a group and marks every row of a group that meets it
  (amended 2026-12-07, ADR 0012).
- A renamed program is not matched by its name, and a record filtered
  out (outside the event set or the date window), or in a file not
  read, is not searched; the overview says what was.
- The third-party content a row carries for this is ATT&CK's technique
  and tactic IDs and names, under ATT&CK's terms, and, for an
  indicator the knowledge base converted from a detection rule, what
  that rule's licence asks of a copy and of a match, under ADR 0006;
  what that is is asked of the knowledge base (amended 2026-12-16:
  ATT&CK's was the only such content).
- The case indicator file is copied into the run folder, so the run
  shows exactly what was matched; the analyser computes no hash of an
  input of its own, and the copy is not hashed (amended 2026-12-07,
  ADR 0009).
- The column took the knowledge base's word and levels, criticality,
  in place of the placeholder priority and its categories (amended
  2026-12-16).
