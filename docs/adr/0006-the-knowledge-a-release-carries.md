---
status: accepted
date: 2026-12-02
---

# The knowledge a release carries

## Context and Problem Statement

This decision is for the analyser's planned pipeline, in work and not
yet released. The analyser takes its artefact knowledge (which events
it reads, what they show, their ATT&CK techniques, their noise rules,
the words on its rows) from a curated artefact knowledge base that is
not public. It makes no network connection, so that knowledge travels
inside each release. An examiner will ask what knowledge a release
relied on, how certain it was, and when it was taken; a contributor
will ask how the knowledge in the code is kept true to its source, how
text in other scripts than Latin is handled, and what the analyser's
own licence covers when its knowledge came from other people's work.

## Considered Options

- Where the knowledge kept for a release is recorded: a snapshot
  published with the code; or a private snapshot, the release's code
  carrying what it relies on.
- Knowledge text outside ASCII: transliterated to ASCII; written as it
  is in a script saved as UTF-8 with a byte order mark; or written as
  escapes in an ASCII script and decoded at load.
- What the analyser's licence covers: only knowledge whose sources ask
  for nothing; or the analyser's own code and data under its own
  licence, with only content copied from another work keeping that
  work's licence.

## Decision Outcome

Chosen option: a private snapshot, the release's code carrying each
kept item with what it rests on; knowledge text written in its own
characters in a UTF-8 script with a byte order mark; and the
analyser's code and data under 0BSD, with only content copied word for
word from another work keeping that work's licence. Because a
published snapshot would show more of a private knowledge base than
any release uses, while the code already carries everything a release
relies on; because transliteration would change values that must match
the records exactly, and escapes hide the text from the person reading
a change; and because the project holds that facts about Windows and
its artefacts carry no one's licence, whichever source they were
learned from, while what is copied from a work keeps that work's.

- A knowledge snapshot holds, for one release, everything the analyser
  takes from the knowledge base, at one point in time: each item in
  the analyser's own words, with the knowledge base's answer on it and
  that answer's certainty, or with the name of the analyser's own
  unreviewed test it rests on. Knowledge the release needs and does
  not hold is an entry too, so the release's list of knowledge gaps is
  derived from the snapshot, never kept by hand.
- The release's code carries each kept item, what it rests on and its
  certainty; the run log and the overview name the point in time.
- A check, kept privately with the snapshot and with the list of the
  analyser's unreviewed tests in use, compares the code's
  tables with the snapshot, field by field, and must find no
  difference before any test bundle or release. It never reads the
  knowledge base. The snapshot is taken again whenever the knowledge
  base announces a change to a subject it holds, and before each
  release.
- The script is saved as UTF-8 with a byte order mark. The knowledge
  it keeps is in the analyser's own form and words wherever that
  serves the analyser better, carrying the knowledge base's meaning
  and certainty: the knowledge base's wording is for those who build
  the analyser, not text for its code. A value the analyser must match
  exactly, an identifier copied from another work, content copied word
  for word under its licence, and any character outside ASCII are
  written as they are, never transliterated or escaped. (Amended
  2026-12-02: it read "knowledge text is kept as the knowledge base
  gives it, in any script".) The
  project's static check names every invisible or confusable character
  in the script by line and code point, and refuses typographic
  quotation marks outside single-quoted strings, so that what a change
  adds is seen when it is reviewed. Outputs carry the real characters.
- The analyser is 0BSD. Content copied word for word from another work
  (its text, its code, a rule's content) keeps that work's licence for
  that part only, ships only under a known licence that is not
  copyleft, and is listed with any notice its licence asks for in one
  third-party notices file in the release. ATT&CK's technique and
  tactic IDs and names on the timeline's rows are such copied
  identifiers and ship under ATT&CK's terms.

### Consequences

- A release whose design needs copied content whose licence is not yet
  known waits for that licence, unless the owner ships it without that
  content, the gap named among its knowledge gaps.
- An examiner reads what a release relied on from the release itself:
  its code's tables, the point in time its runs name, and its list of
  knowledge gaps. The snapshot behind them stays with the project.
