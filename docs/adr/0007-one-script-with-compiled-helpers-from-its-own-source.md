---
status: accepted
date: 2026-12-02
---

# One script, with compiled helpers from its own source

## Context and Problem Statement

This decision is for the analyser's planned pipeline, in work and not
yet released. The analyser is a Windows PowerShell 5.1 script run on
an examiner's analysis machine, where the Eric Zimmerman tools it runs
are already installed. It carries its code and the tables that hold
its knowledge. Some of its work PowerShell alone does too slowly or
could not be made to do: checking the CRC-32 of each entry extracted
from a zip with no reference hash (ADR 0002; amended 2026-12-12: it
read "of every entry in a collection's zip"), and reading a zip split
into zip parts without first joining them into one file on disk. An
examiner will ask what code a run executed and whether it can be
read; a contributor will ask why
the tables are not in data files, and why a PowerShell tool compiles
C#.

## Considered Options

- Where the code and tables live: one script; a script with data
  files beside it; a script with a module beside it.
- The form of the tables in the script: PowerShell literals; CSV text
  read at load.
- Work PowerShell falls short on: PowerShell only; C# compiled at run
  time from source in the script; a precompiled library shipped with
  the script.
- When compiled code is built, and what happens if it can't be: at
  the start of every run, stopping the run on failure; when first
  needed; with a PowerShell fallback.

## Decision Outcome

Chosen option: one script, `noctuary.ps1`, whose tables are PowerShell
literals; C# compiled at run time with Add-Type from source kept in
the script, only where a measurement shows PowerShell falls short;
every helper built at the start of a run unless the same source is
already loaded, a failure stopping the run, with no PowerShell
fallback. Because one file is one thing to hash, publish and read,
with the knowledge beside the code that uses it, where data files
would each need checking against a list only the script could hold;
because literals hold the tables' types and nesting (a noise rule's
several conditions, a join's several records) without a parser of the
analyser's own; because a CRC-32 in PowerShell was far too slow for a
collection's zip, and a PowerShell class could not be made to serve as
a stream over a split zip's zip parts in the form tried, where a
compiled one read them with nothing written to disk; because source in
the script is read in the same diff as the rest of the code, where a
library would be a binary no diff shows; and because a failure found
at the start costs the examiner nothing, while two code paths would
each need testing.

The project's measurements behind this, one run each, warm cache, on
Windows 11 with Windows PowerShell 5.1:

| Measured | Result |
|---|---|
| CRC-32 in PowerShell, over 1 MiB | 2.08 MiB/s |
| Compiled CRC-32 inside a read of a zip's entries (read and inflate included) | 281.85 MiB/s |
| A PowerShell class as a stream over a split zip's zip parts | failed at load, in the one form tried |
| Compiled stream over a 4.25 GiB split zip | 15.952 s, its compile included; nothing written to disk |
| Compiled JSON reader that parses every line, against PowerShell's | 12.6 % faster (9.8 % with its compile) |

- The script is the only file a run reads of its own. Its README,
  licence and third-party notices ship beside it and are never read.
  The tools, and what they ship (maps, batch files), come from the
  analysis machine or a tools folder.
- Each filter a run uses is defined in the script: given on the tool's
  command line where it takes one, otherwise written from the script
  into the run folder (no longer hashed: amended 2026-12-07, ADR
  0009). A batch file the tool ships may be used instead where it
  covers what a run needs with little more. Which filters a tool may
  apply is unchanged: a tool's own date filter only where it keeps
  every record the date window would keep (ADR 0004).
- Each table is checked at load: its required fields present, no
  unknown fields, each value of its type. A table that fails stops the
  run before any input is read.
- Compiled helpers are C# 5, the language the compiler in the .NET
  Framework that Windows ships takes, and use only assemblies Windows
  ships; nothing is installed for them (shown on Windows 11; other
  releases not yet tested). Each helper's type name carries a hash of
  its source. At the start of the run, every helper not already loaded
  in the PowerShell process from the same source (by an earlier run)
  is compiled, all in one call, and each compile is logged with its
  time; the run log says which were compiled and which were already
  loaded.
- A helper is added only where a measurement shows PowerShell falls
  short. There is no timed target to measure against (amended
  2026-12-12): the time a step takes is weighed against what a first
  responder would spend doing the same work by hand, and a helper is
  worth it where it cuts the responder's wait, not where it saves
  time nobody would notice. Reading the tools' JSON output stays in
  PowerShell: a compiled reader that parses every line was 12.6 %
  faster (table above); one that filters lines before parsing them
  has not been measured.
- A run whose helpers can't be compiled, or whose PowerShell language
  mode is not FullLanguage, stops with the cause named.
- Each run records the script's own SHA-256 beside its version. With
  the helpers' source in the script and their type names tied to it,
  that hash identifies the code and the knowledge a run used.

### Consequences

- The Timeline Explorer plugin released with the analyser (ADR 0011)
  is a compiled library, built from source in the repository. It is
  optional and no part of a run: the script never loads it, and the
  reasons above are about the run. (Added 2026-12-07.)
- An analysis machine whose security product blocks the compiler, or
  that enforces a constrained language mode, stops every run until the
  examiner allows it; the analyser does not run in a reduced form.
  How long a cold compile takes is measured before the pipeline is
  built, and how Microsoft Defender at its defaults treats the compile
  on a test machine with Defender, once there is one; a block or a
  slow compile reopens this decision.
- The script is long, and its tables are read in PowerShell's syntax;
  the project's own checks read that syntax rather than the analyser
  being shaped around them.
