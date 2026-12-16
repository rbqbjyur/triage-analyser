---
status: accepted
date: 2026-11-26
---

# What a run's verdict covers

## Context and Problem Statement

This decision is for the analyser's planned pipeline, in work and not
yet released. A run ends with one verdict, PASS, WARN or FAIL (or STOPPED, for a run cut off before its work was
done or refused before it began), and an exit code to match. Many things a run meets are not settled, and the verdict has
to say which of them it covers:

- whether the collection given matches its reference hash, or has none;
- whether every file the run read went through its tool and into the
  outputs without error;
- what the collection holds: an artefact the analyser reads may not be
  in it at all;
- what the knowledge base does not yet hold, so that some cells cannot
  be filled;
- rows resting on knowledge that is not settled, or on a time whose
  zone is not known to be UTC.

The evidence rules the analyser follows say that what cannot be
determined is never reported as fine and counts as not passed. A
verdict that grades everything on that list would almost never be
PASS, and a verdict that grades only the run's own processing would
let an unverified input look verified.

## Considered Options

- Grade everything: the input's verification, the processing, every
  artefact not in the collection, every knowledge gap met and every
  caveated row; PASS only when none is met.
- Grade two checks, intake and processing; show the collection's
  contents, the knowledge gaps, the caveats and the host facts without
  grading them.
- The same two checks, with an extracted collection whose files all
  match its manifest counting as an intake PASS.
- Grade the processing only, with the input's verification as
  information.

## Decision Outcome

Chosen option: two checks, intake and processing, because the
analyser's job is to verify what it was given and to process it
correctly, not to judge the collection. Collecting artefacts is the
collector's scope, and collections differ (latro's, Velociraptor's and
KAPE's targets, an analyst's own), so an artefact not in one is not a
fault of the run. Counting a manifest match as an intake PASS, or
grading the processing alone, would report an input nothing vouches
for as verified, or as fine.

The rule above is read accordingly: the verdict says exactly what it
covers, no check claims what cannot be determined, and a cell that
cannot be filled says so. The rule itself is unchanged.

- Intake:
  - PASS where the collection matches its reference hash: the zip's,
    each zip part's, or one a Velociraptor or KAPE collection's own
    records hold outside the files it covers.
  - WARN where it cannot be verified: no reference hash (an extracted
    collection among them, whatever per-file hashes it holds inside it:
    amended 2026-12-12), a mounted image, loose files, or, in a release shipped without
    knowing what a collector's own records hold, that collector's
    collection. The run still processes everything it can. No
    confirmation is asked, since an unverifiable input is not a mode
    the analyst chooses; it is labelled on the reference-hash line, in
    the Warnings section and in the overview. WARN too where the analyst
    skipped the intake check by its parameter, "intake not checked, at
    the analyst's request: not verified" (amended 2026-12-07, ADR 0009).
    Giving the parameter is the confirmation, as for any mode an
    unprompted run is given.
  - FAIL on a mismatch, both hashes named: nothing is analysed, every
    later check is not run, and the verdict is FAIL, not STOPPED.
  - A split zip that is not complete or not in order is refused before
    analysis, naming the zip part, as any other refusal.
- Processing: every file read went through its tool, each tool's
  output was read, the records each file holds were reconciled against
  the records its tool wrote out (amended 2026-12-16, ADR 0009), every
  record its tools wrote is accounted for (in a
  row, filtered out by the analyser after the run, dropped by a noise
  rule, or not in a row with its reason; what a tool filtered during
  its own run is never part of the sum, and a record not accounted for
  fails the check), and every output was written (no output is hashed:
  amended 2026-12-07, ADR 0009).
  - WARN where the analyst chose to go on without a tool the input needed, its
    files not read at the analyst's request (amended 2026-12-07, ADR
    0009); and where a hive RECmd's lines show dirty is read without its
    transaction logs, which are not in the input: a part read, the one
    thing a collection lacks that is graded (amended 2026-12-12, ADR
    0009). (Amended 2026-12-16, ADR 0009: a file the tool reported
    damaged, and read in part or not at all, was WARN.)
  - FAIL on a processing error: a tool's run failed or its output
    could not be read; a file whose records the tool did not all write
    out, damage included, and a file a tool's error line names (amended
    2026-12-16, ADR 0009); a file the analyser could not read, extract or
    stage; a zip entry that fails its CRC-32 check, in a zip with no
    reference hash (it is not read, and the run goes on: amended
    2026-12-12, which drops the manifest check that stood here); a
    listing in the input that cannot be read (a folder, a zip's
    directory) where a file the release reads could be, named in
    Warnings and among the files not read, the run going on (amended
    2026-12-12); counts that do not reconcile; an output not
    written; and a tool output of an untested form, whose rows are not
    read (amended 2026-12-07, ADR 0009: a tool the run needs that is
    not found stops the run unless the analyst goes on without it).
- The verdict is PASS only when both checks pass, WARN when the worse
  is WARN, FAIL when either fails. Exit codes: 0 PASS, 1 WARN, 2 FAIL,
  3 STOPPED (a fatal error, a write that fails for lack of space among
  them, naming the tool: amended 2026-12-12; Ctrl+C where it can be
  caught, or the loose
  fallback's index reaching its limit, which stops the run before
  analysis; every later check not run; a tool the input needs not
  found, unless the analyst goes on without it: amended 2026-12-07,
  ADR 0009). A refusal is STOPPED too, exit
  3 (amended 2026-11-26): a run declined before any analysis for how
  it was called (a value or argument not accepted, prompts nobody can
  answer, an output parent that cannot be used, an input inside the
  analysis machine's Windows folder or at its system volume's root)
  prints its block on the console alone, as nothing has been written;
  one declined for what the input holds (two collections, nothing
  readable, a split zip not complete or not in order) writes a run
  folder holding only its run log, ending in the same block.
- Not graded, always shown:
  - the collection's contents: the artefacts the release reads that
    are not in the input are listed as "not in the input", never
    "missing", with no reason given bar the collector's own outcome,
    quoted, where a manifest row exists for the file; in-scope
    artefacts the release does not read are listed as "not read by this
    release";
  - the knowledge gaps met, the caveats and the host facts;
  - free space below the rough threshold the release sets, on the
    working folder's or the run folder's volume: a Warnings line; a
    prompted run also shows the free space and asks whether to go on
    (amended 2026-12-12).

  A cell that cannot be filled says "not determined" with its reason
  (knowledge not held, not read, not in the input: the first that holds
  is given); a descriptor whose knowledge is not held shows a stand-in
  instead, only in a release shipped with that knowledge gap named; a
  side of an action that crosses hosts shows `?` instead, its reason in
  the row's caveats (amended 2026-12-08, ADR 0011). The
  result block gives the graded lines first, then information lines
  for the host with its host basis, the knowledge gaps and the caveats.
  The Warnings section lists each caveat with its row count, host bases
  that differ, an event log with no record of the analyser's events,
  each descriptor stand-in in use (its row count also on the
  knowledge-gaps information line), and the other entries decided for
  intake; the overview lists the rest. A Warnings entry never changes the verdict.
  Just before the result block, in every mode, the console gives the
  run's counts as the overview counts them: the timeline's rows, the
  rows with an indicator match and the rows at each criticality level; they are
  shown, never graded (amended 2026-12-12).

### Consequences

- The verdict line names the examined host and says what it covers,
  for example "PASS - WKS-07: zip verified, every file read processed
  (exit code 0)", and the date window where one is given (ADR 0004;
  amended 2026-11-26).
- One exit code, 3, covers every run that did not finish, refused or
  cut off; a caller that must tell the two apart reads the verdict
  line. The codes are stated in the analyser's help and README and are
  part of its contract: a code changed later is a major version.
- An extracted collection checked only against hashes inside it, a
  mounted image or loose files can at best give WARN, since nothing
  vouches for them.
- A run with many caveated rows or knowledge gaps can still PASS; the
  analyst reads those in the Warnings section and the overview, not in
  the verdict.
- A collection that holds few of the artefacts the analyser reads is
  processed as given and can PASS; the overview and the display show
  which of them it held and which it did not.
