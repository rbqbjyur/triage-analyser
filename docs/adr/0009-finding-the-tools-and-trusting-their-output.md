---
status: accepted
date: 2026-12-07
---

# Finding the tools and trusting their output

## Context and Problem Statement

This decision is for the analyser's planned pipeline, in work and not
yet released. The analyser runs the Eric Zimmerman command-line tools
that are installed on the analysis machine, and reads what they write.
It is used in the first hour of a live incident, to get an examiner to
the key artefacts quickly; it is triage, not a forensic examination for
court, which can take weeks. So it records what is quick to record and
needed to cite and repeat its analysis, and spends no run time on
provenance alone.

An examiner will ask:

- where the analyser found each tool, and which build it ran;
- what happens when a tool the input needs is not there;
- how the analyser knows a tool's output is in the form it reads, after
  the tool is updated;
- how it knows a tool read every file it was given, when a tool's exit
  code does not say;
- what it does with a registry hive whose transaction logs hold changes
  not yet written into it;
- whether a tool can change the evidence, read the live machine, or
  send anything over the network;
- what is hashed, and why not more.

## Considered Options

Finding a tool:

- The tools folder given for the run; otherwise PATH; otherwise, in a
  prompted run, a question for a folder.
- The record an installer keeps of what it installed first, then PATH.

A tool the input needs and that is not found:

- Stop the run before analysis.
- Go on, its files not read, as a processing failure.
- Stop, and let the analyst go on knowingly: at a prompt, or by naming
  each tool to go without.

What gates a tool's output:

- The tool's version against the version tested.
- The output's form (a CSV's header, a JSON record's keys) against the
  form tested.

How processing is judged:

- From each tool's exit code.
- From each tool's console: its counts against the files it was given,
  and its lines marking a file read in part or not read.
- From each tool's console, and the records each file holds reconciled
  against the records the tool wrote out (added 2026-12-16).

What shows a hive whose transaction logs hold changes not yet written
into it (added 2026-12-16):

- The analyser's own reading of the hive's header.
- The lines of the tool that replays the logs.

A hive whose transaction logs are present:

- Read it once, with its logs applied.
- Read it twice, with and without its logs, and keep where each value
  came from.

What is hashed:

- The input once, against the collector's record, and every output.
- The input once, against the collector's record; outputs not hashed.
- The input once, and each staged input again after each tool's run.

Recording each tool:

- Its path, version, SHA-256 and code signature.
- Those, and the version it prints set against its file's version.
- Those, and each file checked against an installer's record.

## Decision Outcome

Chosen options: the tools folder, then PATH, then a prompted run's
question; stop for a missing tool, with a knowing way on; gate on the
output's form; judge processing from the console and from each
file's records reconciled against what its tool wrote out; read a
dirty hive with its logs both ways, the tool's lines showing which
hives are dirty; hash the input once, never the outputs;
record each tool's path, version, SHA-256 and signature. Because an
analyst may have installed the tools any way at all, and an
installer's record is one installer's, not the analyser's to rely on;
because a timeline without a tool's artefacts should not look
complete, while an experienced analyst who knows a tool is not needed
must not be held up; because a newer tool is presumed to work as the
tested one until its output shows otherwise, and its output's form is
what the analyser actually depends on; because the tools have exited 0
over damaged files and 1 with some outputs written, so an exit code
alone cannot show a whole read; because a tool has dropped the records
of a damaged event log with no line, no error counted and exit 0, and
the records of a damaged hive with only warning lines, so its console
alone cannot show a whole read either (added 2026-12-16); because
neither reading of a hive
whose logs hold pending changes was shown to hold everything the other
does; and because everything after intake derives from the input as
intake checked it, once, so hashing it again spends the incident's
time on provenance alone.

- **Finding a tool.** A tools folder given for the run is used alone.
  Otherwise each tool is looked up on PATH; a prompted run then asks
  for a folder for any tool still missing, naming them. No installer's
  record is read. The newest .NET build found is used; an older build
  only where it is the only one found, under the same gate on its
  output's form. The run log records each tool's path.
- **A missing tool.** Once the input is listed, and before intake's
  hash, the run works out which tools that input needs and finds them
  all: an input with only event logs never needs the tool for the file
  system's records. A missing tool stops the run there, naming each one
  and where the run looked. A prompted run then offers three choices:
  give a folder, stop (exit 3), or go on without it. An unprompted run
  stops (exit 3) unless the analyst names every missing tool to go
  without on the command line; a missing tool not named still stops
  it, so the option cannot be given by accident or hide another missing
  tool, and a named tool that is found runs as usual, with a line
  saying so. Going on without a tool, either way, makes processing
  WARN (exit 1): the files it would have read are named in the Warnings
  section and on the console, "not read at the analyst's request",
  with their count.
- **The output's form.** Each tool output's form is checked against the
  form tested: a CSV's header exactly, a JSON record's keys each one of
  those tested (some tools leave out an empty key). An output of
  another form is not read, is kept, and fails processing, naming the
  output. The version is not a gate, and a version other than the one
  tested is not shown: keeping the tools and the analyser current, or
  reporting a changed form, is the analyst's.
- **Each tool recorded.** The run log records each tool's path, the
  version from its file, the SHA-256 of the program files the run
  starts, those of the plugin libraries RECmd loads included (amended
  2026-12-16), and its Authenticode state and signer; a signature that is
  invalid, or not the tool's vendor's, is a line in the Warnings
  section and stops nothing. Where a tool reads map files, a digest over
  the map files read is recorded, so the output can be reproduced. The
  version a tool prints is not compared with its file's.
- **Processing judged per input file.** Each tool's console is read as
  the tool runs, by rules in the script alone (no judgement outside
  them), and the records each file holds are reconciled against the
  records the tool wrote out for it (added 2026-12-16). A file fails,
  named in the run's records: where the tool wrote out fewer of its
  records than it holds, whatever the reason, damage included, since
  the run cannot tell records lost to damage from records the tool
  dropped; where a line at error level names it; and where it was not
  read, with no reason the tool gives (amended 2026-12-16: a file the
  tool reported damaged, and read in part or not at all, was WARN, as
  the evidence's state). A run that went wrong fails too: a count of
  the tool's that does not reconcile with the files it was given (for
  RECmd, the hives it found: amended 2026-12-16), and any line at error
  level the analyser has no reading for. What shows the records an
  event log file or a hive holds is the knowledge base's to state.
  Outputs a tool wrote are read even where it exits 1, the failure put
  to its file. The outcome for each file goes into the analyser's
  records and is summed up in the overview. The console itself is not
  kept, and a tool's own console-log file is turned off where the tool
  has an option for it, otherwise left as the tool wrote it.
- **The registry host facts.** The registry values the host facts need
  are read by the analyser's own batch file for RECmd, defined in the
  script and written into the run folder: one process for each hive,
  every entry with RECmd's plugins disabled, so that each value comes
  out as itself rather than as a plugin's summary of its key (the
  project's tests showed a plugin's rows in place of the values), and
  binary values included as their bytes.
- **Hives and their transaction logs.** Each hive is read with its
  logs applied where they are in the input. RECmd's own lines show
  which hives it found holding changes not yet written into them and
  replayed: they show that a replay happened, not that the logs were
  the hive's own or that every entry was applied, and nothing more is
  claimed from them (amended 2026-12-16: the analyser read each hive's
  header first, to find such hives). Any other hive is read once. Such
  a hive whose logs are present is read a second time, as the hive file
  alone (staged without its logs), the second readings in parallel.
  Each value keeps where it came from, as far as the two readings show
  it: the hive file (the same in both readings), the transaction logs
  (only with the logs applied, or changed there), or the hive as it was
  before its logs were applied (only in the hive file alone). Such a
  hive whose logs are not in the input is read as it is (RECmd given
  `--nl true`, without which it refuses the hive and exits 1: the
  knowledge base, run, at `2a97852`), with the caveat "read from a hive
  whose transaction logs were not in the input" on what rests on it,
  and processing WARN. The same applies to each tool that reads hives.
- **The evidence.** No input is hashed again after a tool's run. No
  output path the run gives a tool may name a staged input or lie in a
  folder that holds one. No tool is started without its input option,
  so none reads the live analysis machine instead, and the run log
  records each command line. A tool that takes a folder for its own
  temporary copies of the evidence (`--temp`) is given one under the
  run's working folder, removed with it: without it, several write
  such copies into their own install folder (AmcacheParser: the
  knowledge base, at `2a97852`; SQLECmd, SrumECmd, SumECmd and WxTCmd:
  the project's findings, not yet reviewed by the knowledge base;
  added 2026-12-12).
- **The network.** Each tool process is started with
  `Exceptionless__Enabled=false` in its own environment, never in the
  machine's, to turn off its error reporting, since an error report
  can carry evidence paths; the run log records it. No command-line
  option for it is known. Whether the setting stops every tool's
  network attempts is checked for each tool, and the build's tests
  check that it changes none of a tool's outputs.
- **The culture.** Each tool process is also started with
  `DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=1` in its own environment,
  .NET's invariant globalisation mode, so that what a tool writes does
  not depend on the analysis machine's culture: the analyst reads
  ISO 8601 times on a UTC timeline wherever the analysis is done (a
  tool that writes the analysis machine's local time, as SQLECmd's JSON
  over the Windows Timeline database does (the knowledge base,
  inferred, at `2a97852`), is not changed by it: ADR
  0010; added 2026-12-12); the run log records it (added 2026-12-12;
  the times read: ADR 0010). The tools still read artefacts written
  under any culture: what they parse is theirs.
- **Hashing.** The input is checked once, at intake (ADR 0002), unless
  the analyst skips that check (below). Nothing in an extracted
  collection is hashed (amended 2026-12-12: the files the run read were
  compared with their manifest rows as staged); the entries extracted
  from a zip with no reference hash are checked against their CRC-32
  as they are written (ADR 0002).
  The analyser's outputs are not hashed, and the run folder holds no
  list of hashes: the filters, the batch file and the case indicator
  copy are still written there, so a run can be repeated, and the
  script's own SHA-256 and each tool's are recorded.
- **Skipping the intake check.** An analyst short of time, for
  containment, may skip the intake check with a parameter: the run then
  says "intake not checked, at the analyst's request: not verified" in
  its header, Warnings section, run log and overview, records the
  input's path, size and times, which help match a later check to it
  but do not show that its bytes are unchanged, and gives WARN (exit
  1). Giving the parameter is the
  confirmation; a prompted run always checks. The later check is a
  normal run of the same input; there is no mode that only verifies.

The two parameters this adds, for going on without a tool and for
skipping the intake check, join the command line of ADR 0003; their
names are settled with the help.

### Consequences

- A run on an analysis machine missing a tool its input needs never
  gives a timeline that looks complete without the analyst choosing it.
- After a tool update that changes an output's form, that output fails
  processing until the analyser is updated; the analyst sees which.
- A damaged file whose records the tool did not all write out fails
  processing, so a collection holding one gives Processing FAIL (added
  2026-12-16).
- A dirty hive with its logs costs two readings in place of one. If the hive file alone is shown never to add anything to
  the reading with logs applied, the second reading goes.
- What a tool's console prints for a partial or failed read, and its
  counts, and what shows the records each file holds, must be known for
  each tool and each kind of file before its outputs are judged by
  them; a line the analyser has no reading for fails processing until
  it does.
- A run folder can no longer be checked against hashes of its own:
  the outputs derive from the input as intake checked it, and an
  analyst who hands them on hashes them as any evidence they hand on.
