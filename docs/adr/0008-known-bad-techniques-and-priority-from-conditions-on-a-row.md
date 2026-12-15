---
status: accepted
date: 2026-12-02
---

# Known-bad, techniques and priority from conditions on a row

## Context and Problem Statement

This decision is for the analyser's planned pipeline, in work and not
yet released. The analyser is an aid for the first hour of an
incident: it keeps noise off the timeline it makes of one host's
records and brings forward what an analyst should look at first. It
does not do the analysis or write the report. Three things decide what
is brought forward:

- known-bad: what in the input matches a condition the knowledge base
  holds as bad behaviour, or a case indicator the analyst gives;
- the ATT&CK techniques a row is tagged with;
- the order in which an analyst can sort rows so that leads come first.

Detection rule sets such as SigmaHQ's and Hayabusa's already describe
bad behaviour, in Sigma's rule format. The analyser takes its artefact
knowledge from a curated knowledge base, which takes such rule sets in
among its sources. An examiner will ask why the analyser runs no Sigma
rules, why a row carries the techniques it does and no others, what its
ordering rests on, and whether it ever says a host is clean.

## Considered Options

- Where known-bad comes from: the knowledge base's conditions alone;
  those and case indicators given at run time.
- Detection rules: an evaluator of Sigma's rule format written in
  PowerShell; rules translated into the analyser's own form, carrying
  the rule authors' attribution on every match; the knowledge base's
  own conditions only, the rule sets among its sources; programs made
  for attack only.
- Which techniques a row carries: every technique tied to any of its
  kinds of record; those whose tie's condition holds on this row; those
  of known-bad rows only; and for each, all shown or a ranked few.
- What brings leads forward: a threshold on the knowledge's
  certainty; a number score; ordered categories of how likely a row is
  to be a tell.
- Whether the overview gives the host a state of its own.

## Decision Outcome

Chosen option: known-bad, a row's techniques and its priority all come
from conditions the knowledge base states, tested on the row's own
values in the analyser's own form; detection rule sets reach the
analyser only through the knowledge base; the analyst may add case
indicators; and every row carries a priority, one of a set of ordered
categories, by which leads can be sorted first. Because an evaluator
of another program's rule format is a second interpreter to keep in
step with that format, which the project's coding rules refuse;
because copied rule content would bring a second source of knowledge,
beside the knowledge base and outside its certainty, and an
attribution line onto matched rows; because a technique tied to a kind
of record would put on every row made from that kind everything the
kind can show; because a search of the timeline misses the rows a
noise rule dropped, while a case indicator is tested before any noise
rule; because a number score would claim a precision the analyser does
not have; and because what an analyst needs is not how certain the
knowledge is but how likely this particular thing is to be a tell.

- Known-bad covers bad behaviour of every kind the knowledge base's
  sources describe, a program made for attack being one kind among them;
  others are, for instance, a system process run from a folder other
  than its own. It is tested on the row values, taken once from the
  records of its action when they are joined into its row, so a process
  start carries its parent's values where its records give them, and
  before any noise rule drops a
  row (ADR 0005). The conditions use one list of named forms, those
  the knowledge base's conditions need, a pattern form among them where
  a condition needs one, applied by the same evaluator as the noise
  rules; no other program's rule format is emulated. Noise rules use
  the same list (amended 2026-12-12: it read "Noise rules keep their
  forms"; amended 2026-12-15: it read "one closed list of literal forms"
  and "no pattern language is used").
- A program is matched by its name, never by a file hash: it is as
  noteworthy in every artefact that names it as in one that records its
  hash.
- A technique is on a row when the knowledge base ties it to the row's
  action, to one of its records, or to a known-bad condition the row
  matches, and the tie's own condition holds on the row's values. Every
  such technique is shown, the strongest tie first, as the knowledge
  base rates it; none is cut to keep a top few.
- Every row has a priority, one of a set of ordered categories, rating
  how likely the row, its action with its values, is to be a tell: how
  strongly it indicates malice, and how common it is on a host of its
  role. A kind of action can be common while one row of it, with its
  values, is not: running a program is common, running a credential
  theft tool is not. The categories, and how each of those ratings maps
  onto them, are agreed with the knowledge base. A row's priority is the
  highest that any of its matches, or its action, earns.
- A row of which nothing is stated has the priority "not stated". It is
  never shown as low: only known noise is kept off the timeline, never
  the unknown. Each priority value carries an order prefix, so that
  sorting the column as text, in ascending order, puts the top category
  first and "not stated" last. The timeline is in order of row time
  until the analyst sorts it.
- Case indicators are given in an optional UTF-8 text file on the
  command line, never prompted for: one literal value per line, such as
  a file name, an address or an account (no file hashes), with blank
  lines and lines starting `#` skipped, compared without regard to case.
  A case indicator matches a row's value when equal to it whole, or to a
  path's last part. A row matching one matches known-bad, is never
  dropped by a noise rule, and has the top priority. A file that cannot
  be read, or a line holding a control character, is refused before the
  run starts.
- A match shows on its row: its techniques; its descriptor, the
  action's own expanded, by a prefix, an addition or a change, with what
  made the row known-bad, such as the behaviour or the name matched, for
  a condition and a case indicator alike; its priority; and which
  condition or case indicator it matched. The descriptor is what an
  analyst reads first on a row, so the match shows there and not only in
  a column of its own. It is not repeated in the Warnings section: a
  match is a lead in the evidence, not a doubt about the run's results.
- The overview gives the number of rows on the timeline, the number of
  known-bad rows (added 2026-12-12: the console's counts are taken from
  these, ADR 0003), the number of rows in each priority category, "not
  stated" among them, each case indicator matched, with its number of
  rows, and each not matched, and what was searched: what the run made
  rows of, within the date window (ADR 0004), not the whole collection.
  It lists no rows and gives the host no state of its own: a run with no
  known-bad match never says a host is clean.

### Consequences

- What the knowledge base does not yet state (a condition, a tie's
  condition and how strongly it shows its technique, a priority) is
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
- The only third-party content a row carries for this is ATT&CK's
  technique and tactic IDs and names, under ATT&CK's terms (ADR 0006).
- The case indicator file is copied into the run folder, so the run
  shows exactly what was matched; the analyser computes no hash of an
  input of its own, and the copy is not hashed (amended 2026-12-07,
  ADR 0009).
- The priority column's name and its categories may change when the
  knowledge base gives its own words for them.
