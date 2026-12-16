---
status: accepted
date: 2026-11-21
---

# A collection is verified once, on input, and taken as one host

## Context and Problem Statement

This decision is for the analyser's planned pipeline, in work and not
yet released. It reads one host's triage collection a run: a
collector's zip or the zip parts of its split zip with the collector's log,
an extracted collection, a Velociraptor or KAPE collection, a mounted
image, or loose files. It runs Eric Zimmerman's tools over the files
they need: those on disk where they are, a zip's entries extracted into
a working folder of its own (amended 2026-12-12).

Two questions decide what intake costs and what an analyst can rely
on afterwards:

- How often the input is hashed: once, against the collector's own
  record, or again at every step (each file extracted, each file
  staged, before and after each tool), and whether the analyser hashes
  what no record vouches for.
- Which host the timeline's rows belong to, when the files given
  carry the host's name in different places, or not at all.

## Considered Options

Verification:

- Verify once, on input: the zip, or each zip part, against the
  SHA-256 the collector's log recorded; nothing beneath a verified zip
  hashed again.
- Hash each entry again as it is extracted and staged, against its
  manifest row, as well as the zip.
- Also check a verified zip's entry list against its manifest, each
  entry by its path and size.
- Hash, once as received, an input no reference hash vouches for (a
  zip without one, loose files), so the run records what it read.
- On a hash mismatch, analyse anyway, with the failed check at the head
  of the Warnings section, rather than stop.
- For an extracted collection, which nothing vouches for: check
  nothing, and report it unverified.
- For a zip with no reference hash: check each entry extracted against
  the CRC-32 the zip stores for it, or test the whole zip once, or
  check nothing (added 2026-12-12).

The host:

- Take everything given as one host unless something shows otherwise,
  the host's name from the best host basis present, a disagreement
  shown.
- Refuse the run when two host bases disagree.
- Mark every run through the loose fallback "one host assumed, not
  checked", whether or not anything disagrees.
- Let only a hive inside the collection set the host, a hive placed
  beside it counting as a cross-check alone.

## Decision Outcome

Chosen options: verify once, on input, because a zip whose SHA-256
matches the one the collector's log recorded is, at intake, the zip
that log describes (as far as the log itself can be trusted), and
hashing each extracted file again, or checking the entry list, adds
nothing about the zip's integrity (an examiner verifies an image once
and works from it): what either could still catch, the collector's
manifest disagreeing with its own zip or a fault in extraction, is not
looked for beyond what the run meets; hash an input only to compare it
with a hash the collector recorded, because the analyser verifies what
it was given and does not begin a chain of custody of its own; stop on a
mismatch, because the fix for a bad zip is to fetch it again, and
nothing inside it can vouch for it; read an extracted collection as
it is, unchecked, because a manifest in the same folder vouches for
nothing and comparing with it is a second read of the analyst's own
copy (amended 2026-12-12: its files were compared with the manifest as
they were read); check each entry extracted from a zip with no
reference hash against its CRC-32, because that is computed on bytes
already in hand, while a test of the whole zip reads every entry,
those the run does not need too (added 2026-12-12); and
take the input as one host unless something shows otherwise, because
the pipeline reads one collection a run, attribution needs a single
host, and the people who run it do not mix hosts' artefacts in one
input, with every disagreement shown rather than refused or
reconciled, and a hive placed beside the collection second, after one
inside it, as the analyst's own retrieval.

- The zip, or each zip part, is checked against the collector's
  log. A mismatch stops the run before analysis, naming both hashes.
  A split zip must be complete and in order, every zip part but the last
  of the collector's fixed size, and, where the log is given, exactly
  the zip parts the log lists; otherwise it is refused before analysis,
  naming the zip part.
- The analyst may skip the hash checks, the zip's or each zip part's
  against the log, by a parameter, for
  results before the input is verified; a split zip is still refused
  when it is not complete or not in order. The run is then labelled
  not verified and gives WARN (amended 2026-12-07, ADR 0009).
- A verified zip is taken as written. Each entry the run reads takes
  its source path from its manifest row (the collector's
  `collection.csv`); an entry it reads with no manifest row, or a
  manifest row it needs whose entry is not in the zip, is named in the
  Warnings section when met. A manifest row that records a file the
  collector could not write is an uncollected file, reported as one with
  the collector's outcome.
- With no reference hash (no log, a log that names no hash, a hash the
  collector could not calculate), the zip is read as it is, not hashed,
  and reported as unverified, "no reference hash"; the run log names it
  by path, size and times. Zip parts that do carry a hash are still
  checked against it. A log that names no hash for the zip is not tied
  to it: nothing from it is used for the host or the version, and it is
  named in Warnings. Each entry the run extracts from such a zip is
  checked against the CRC-32 the zip stores for it, on the bytes as
  they are written, with no second read; an entry that fails is not
  read, fails processing, and is named in Warnings. A verified zip's
  entries are not checked (amended 2026-12-12).
- An extracted collection with no reference hash has nothing that
  vouches for it (a Velociraptor or KAPE collection whose own records
  hold one: below). It is read as it is, where it is, not hashed, and
  reported as unverified, "no reference hash" (amended 2026-12-12: each
  file the run read was compared with its manifest row's SHA-256, the
  collection "manifest only"; a manifest in the same folder vouches
  for nothing, and the compare was a second read of the analyst's own
  copy).
- A Velociraptor or KAPE collection is checked once against its own
  records, as a latro collection is: a SHA-256 those records hold
  outside the files it covers is a reference hash, so the collection
  is verified or fails the check. Where they hold per-file hashes
  inside the collection only, or none, it is read as it is, "no
  reference hash", with no per-file compare (amended 2026-12-12). Only in a release
  shipped without knowing what those records hold is such a collection
  unverified for that reason, "the collector's records not held"
  (amended 2026-11-26). A mounted image is read unverified,
  "not verified by the analyser", as it is mounted, with no check that
  the mount is read-only: verifying the image, and how it is mounted,
  are left to the analyst and the imager's own tools (amended
  2026-12-12).
- Loose files are not hashed and are unverified, "no reference hash". A
  loose file that shares a name with a file in the collection is hashed
  against that file's manifest hash, to find a duplicate.
- The host's name comes from the first host basis present: a SYSTEM
  hive inside the collection (or on the mounted image's Windows disk
  volume); a SYSTEM hive placed beside it, when the folder holding the
  collection is given; in an input with no collection, a SYSTEM hive
  among the loose files; the collector's own record of the host, from a
  log tied to the zip or its zip parts by hash; the zip's or folder's
  name. Every other host basis present is shown with its value. A host
  basis that differs goes in Warnings, naming each value and where it
  came from, and is never reconciled. Two collections in one input are
  refused. With no host basis, the host is "not determined". A run
  through the loose fallback says that one host is assumed, not
  checked.

### Consequences

- The check covers the input as received, against the collector's
  log, and is only as good as that log: a zip and a log changed
  together before intake still agree. A verified zip's entries are not
  checked against their manifest rows, and a fault in extraction or a
  change after intake, to the zip or to an extracted entry, is not
  looked for.
- An input no reference hash vouches for is hashed only to find a loose
  file that duplicates a collection's file; a zip of that kind is
  checked entry by entry against its own CRC-32, which shows damage,
  not a change made with care, and the run's record
  names it by path, size and times, so it cannot later show which
  bytes it read; that is left to the analyst's own custody of the
  input.
- A loose file placed beside the wrong collection is taken as from that
  collection's host. Only a disagreement between host names, where the
  loose files carry one, shows it.
- Two hosts' files in one folder read without a collection are taken
  as from one host. Where their host names differ, the
  difference is shown in Warnings; the rows are not split.
- An extracted collection with no reference hash, or loose files, can
  never be reported as verified: nothing vouches for them. A file
  changed in an extracted collection after collection is not found by
  the analyser (amended 2026-12-12).
